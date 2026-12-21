# parsec.sdr

Zero-dependency, Sidra-native, compiler-grade parser combinators & Direct-Style algebraic-effect parsers (`native`, `wasm-gc`, `js`, `ios`).

## Highlights

- **Direct-Style algebraic-effect parsing (`parsec.direct` — L1 Cursor + L2 Abort, zero L3, zero closure allocation)**:
  - Orthogonal effect split: pure **Layer 1** `effect ParseCursor s` (tail-resumptive cursor evidence, installed once at `runParse*`) + dedicated **Layer 2** `effect ParseAbort` (abortive failure with LIFO `defer` unwinding, zero collision with user `std.eff.Fail e`), aliased as `Parse s`, `ByteParse`, and `TokParse t`.
  - Write grammars as plain `def` functions using native `while` loops, ordinary `let` statements, and zero-closure direct combinators (`orElse`, `tryParse`, `attempt`, `opt`, `manyVec`, `sepByVec`, `between`, `delimited`, `pratt*`, `recover`).
  - Bidirectional compatibility bridge: `instance Reflect (Parser s a) a {ParseCursor s, ParseAbort}` lets any existing `Parser s a` / `ByteParser a` / `TokParser t a` run with `?` inside Direct-Style code (`quotedString?`, `floatLit?`, `ident?`), alongside `liftParser`, `liftResult`, `toParser`, `reifyParse`, and `runParseCursor`.
- **Classic transparent `Parser s a` combinators (100% backwards-compatible)**:
  - `pub type Parser s a = s -> Result a ParseFail` — a transparent function alias over register-unboxed `Result a ParseFail` (`{ i32, a, i32 }`, zero heap allocations on both `Ok` and `Err`).
  - Write grammar rules as plain Sidra `def` functions using native `?` and ordinary mutual recursion — zero Haskell-style currying operators (`<$>`/`<*>`/`*>`/`<*`/`>>=`) or `MkParser` wrappers — while composing seamlessly with `<|>`, `sepByVec`, `sepEndByVec`, `between`, `delimited`, `opt`, `manyVec`, `pratt`, and `recover`.
- **Dual-cursor `Cursor s snap | s -> snap` (`ByteCursor` + `TokCursor t`)**:
  - One combinator set works identically over raw UTF-8/byte buffers (`ByteCursor`) and pre-lexed token arrays (`TokCursor t` via `tokenize` / `tokenizeWith`).
  - Built-in newline-sensitive disambiguation (`hadNewline` / `sameLine` for `f(x)\n(y)`) and snapshot-safe `pushToken` splitting (e.g. splitting `>>` / `>>>` into `>` when closing nested generic types `Map<String, Vec<Option<Int>>>`, including atomic rollback on `backtrack` / `<|>`).
- **Dynamic Pratt precedence engine**:
  - `pratt` / `prattInfix` / `prattPrec` handle prefix unary ops (`-x`, `!x`), newline-aware postfix chains (`f(args)`, `.field`, `?`), and runtime-queried `1..N` precedence + left/right associativity for custom symbolic operators in a single register tail loop.
- **Compiler-grade 1D Sidra diagnostics & multi-error `recover`**:
  - `formatParseError` / `formatParseErrors` emit Sidra's 1D diagnostic format (`file:line:col: error[parse]: ...` + `near:` + `line N:` + `hint:`).
  - `recover(p, syncUntil, fallback)` + `parseTokensRecovering` / `parseRecovering` synchronize to `;` or declaration boundaries to return both a partial AST and all syntax errors in one pass.
- **Hardware SIMD & Clinger IEEE-754 fast paths**:
  - `std.simd` 16B/32B `U8x16`/`U8x32` fast paths for `quotedString` / `quotedStringSpan`, `ident` / `identSpan`, `skipSpaces`, `skipTrivia` (whitespace + `//` comments), `takeUntilByte`, and 256-byte `SimdByteSet` LUT scanners (`takeWhileByteSet`, `takeWhileChars`, `takeUntilByteSet`).
  - Clinger IEEE-754 exact register fast path for `floatLit` (`mant <= 2^53 - 1`, `|exp10| <= 22`, zero substring allocation).

## Installation

Add `parsec` to your `sidra.toml`:

```toml
[deps]
parsec = { git = "github.com/sidra-lang/parsec.sdr", version = "0.3.1" }
```

## Quick Example (Direct-Style `effect ParseCursor` L1 + `ParseAbort` L2)

```sidra
use parsec.{InfixInfo, ByteParse, runParse, quotedString}
use parsec.direct as p

def parseAtom(): Int / ByteParse =
    if (p.peek() == 40) {
        p.eatSymbol("(");
        p.commit();
        let v = parseExpr();
        p.expectSymbol(")", "close `(` with `)`");
        v
    } else p.lex(() -> p.decInt())

def parseOp(): InfixInfo Int / ByteParse = {
    let b = p.peek();
    if (b == 43) { p.eatSymbol("+"); InfixInfo { op: 43, prec: 1, rightAssoc: false } }
    else if (b == 42) { p.eatSymbol("*"); InfixInfo { op: 42, prec: 2, rightAssoc: false } }
    else p.fail("operator")
}

def parseExpr(): Int / ByteParse =
    p.prattInfix(() -> parseAtom(), () -> parseOp(), (a, op, b) -> if (op == 43) a + b else a * b)

// Legacy `ByteParser` combinators lift seamlessly via `Reflect` (`?`):
def parseNamedValue(): (String, Int) / ByteParse = {
    let name = quotedString?;
    p.skipSpaces();
    p.expectSymbol("=", "write `\"name\" = <expr>`");
    (name, parseExpr())
}
```

## Benchmarks (`sidra bench`, Apple Silicon)

| Benchmark | Combinator `Parser a` | Direct-Style `ByteParse` (L1+L2) | Speedup |
| --- | ---: | ---: | ---: |
| Arithmetic expression (`chainl1 + fix` vs Direct-Style) | 954.8 ns | **291.0 ns (3.44M ops/s)** | **3.28×** |
| 1,000-string JSON array (`Vec`) | 39.20 µs | **13.16 µs** | **2.98×** |
| Nested S-expr (100 forms) | 99.84 µs | **35.76 µs** | **2.79×** |
| 1,000-float JSON array (`Vec`) | 23.70 µs | **13.22 µs** | **1.79×** |
| 17.8 KB nested JSON (200 objects, full DOM) | 73.94 µs (~241 MB/s) | **47.05 µs (~378 MB/s)** | **1.57×** |

## Migrating from `v0.2.x` to `v0.3.0`

`v0.3.x` moves all explicit diagnostic spans, lazy token readers, custom EOF offsets, and 64-bit monotonic `pushToken` stamps directly onto their owner values (`CursorCtx`, `TokCursor`, `TokSnap`), eliminating all global mutable state so discarded cursors/closures are immediately collected by GC and `pushToken` / `curSave` / `curRestore` / `curMoved` execute in strict `O(1)` time regardless of both parse history and current `pushed` stack depth.

- **Unchanged (100% source-compatible)**: `Parser`, `ByteParser`, `TokParser`, the 10-method `Cursor` concept, 4-field `ByteCursor`, `newByteCursor`, `newTokCursor`, `newTokCursorEof`, `newTokCursorLazy`, `parse*`, `parseTokens*`, `tokenize*`, and all combinators / scanners.
- **Low-level struct & snapshot updates**:
  1. **`CursorCtx` (`aux: CursorAux` + `ctxDiagsRev`)**: `CursorCtx` stays within Sidra's 64-byte register unboxing budget by storing rare explicit span endpoints (`failSpan` / `ctxFailSpan`) and recovered diagnostics in `aux: CursorAux` (`AuxNil` on normal parses). Replace direct `ctx.diagsRev` field reads with `ctxDiagsRev(ctx)` (and use `ctxErrEnd(ctx)` / `ctxFurthestEnd(ctx)` to inspect explicit span endpoints).
  2. **`TokSnap t` (`curSave` on `TokCursor t`)**: `Cursor (TokCursor t) (TokSnap t)` replaces the raw 3-tuple `(Int, Int, List (TokEntry t))` with the 24-byte unboxed `TokSnap { idx, lastEnd, pushed, stamps }` struct; each `pushToken` allocates a strictly monotonic 64-bit stamp whose top-of-stack value uniquely identifies the entire immutable tail, so `curSave`, `curRestore`, and `curMoved` are all `O(1)` across any number of simultaneously live snapshots without requiring `Eq t`. Read `tokSnapIdx(snap)`, `tokSnapLastEnd(snap)`, `tokSnapPushed(snap)` (or annotate `let snap: TokSnap T = curSave(c)` before reading `.idx`) instead of tuple destructuring.
  3. **`TokCursor t` struct literal**: `TokCursor` now owns `eofOff: Int`, `pushStamps: Cell (List Int64)`, `nextStamp: Cell Int64`, and `fetchTok: Option (Int -> TokEntry t)` directly; prefer `newTokCursor`, `newTokCursorEof`, or `newTokCursorLazy` over raw struct literals (if constructing `TokCursor` directly, initialize both `pushed` and `pushStamps` to `Nil` and mutate the pushed stack via `pushToken` / `bumpTok` / `curRestore` so the stamp stack stays paired).

## Verification

```sh
MACOSX_DEPLOYMENT_TARGET=14.0 sidra check
MACOSX_DEPLOYMENT_TARGET=14.0 sidra doc parsec
MACOSX_DEPLOYMENT_TARGET=14.0 sidra test
MACOSX_DEPLOYMENT_TARGET=14.0 sidra bench
```
