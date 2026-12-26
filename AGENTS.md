# AGENTS.md — Maintenance & PR Rules (`parsec.sdr`)

Zero-dependency, Sidra-native, compiler-grade parser combinator library for Sidra (`native`, `wasm32`, `js`, `ios`).

## Branch, Worktree & Pull Request Workflow (No Direct Push to `main`)

`main` is protected on GitHub and gated by `Test (linux-x86_64)` and `Test (darwin-arm64)`.

1. **Never edit or commit directly on `main` in `~/code/parsec.sdr`**:
   - Keep `~/code/parsec.sdr` strictly on clean `main` (`git pull --ff-only`).
   - Always open an isolated `git worktree` on a feature/fix branch (`git -C ~/code/parsec.sdr worktree add -b <type>/<topic> <workspace>/parsec-wt origin/main`).
2. **Open a Pull Request & wait for CI before merging**:
   - Push your branch (`git push -u origin <branch>`), open a PR via `gh pr create`, and merge only after CI passes.
   - Do not self-merge breaking public API changes without user review.

## Performance & Architecture Invariants (`v0.3+`)

1. **Zero external dependencies**: keep `sidra.toml` free of `[deps]` so `parsec` stays 100% pure Sidra and builds cleanly across `native`, `wasm32`, `js`, and `ios`.
2. **Sidra-native Direct-Style (`parsec.direct`) + transparent `Parser` combinators**:
   - `parsec.direct` separates **Layer 1** `effect ParseCursor s` (tail-resumptive cursor evidence) from **Layer 2** `effect ParseAbort` (abortive failure with LIFO `defer` cleanup), keeping all direct-style parsers strictly at L1/L2 (zero L3, verified via `sidra build --report-effects` and `-Deffect-l3`).
   - `pub type Parser s a = s -> Result a ParseFail` must remain a transparent function alias over register-unboxed `Result a ParseFail` (no `Mk*` wrappers, no Haskell currying operators `<$>`/`<*>`/`*>`/`<*`/`>>=`; only `<|>` as symbolic choice operator), bridged seamlessly into Direct-Style via `instance Reflect (Parser s a) a {ParseCursor s, ParseAbort}` and `toParser`.
   - Keep per-step value & state structs (`Span`, `CursorCtx`, `ByteCursor`, `TokEntry`, `TokSnap`, `InfixInfo`, `ScopedOverrideState`) within Sidra's `<= 64B` single-constructor unboxing limit.
3. **O(1) slicing only**: always use `ptrSliceFromStr(src, start, len)` on hot paths — never `strSlice` (which rescans `strlen`).
4. **Self-TCO register loops**: keep hot repetition (`manyVec`, `sepByVec`, `foldMany`, `pratt*`, `recover`) and scanner loops tail-recursive rather than allocating `Cell`s inside per-token loops.
5. **Zero global mutable state**: cursor, context, and snapshot metadata (`CursorAux`, `eofOff`, `fetchTok`, `pushStamps`, `nextStamp`) must live directly on its owner (`CursorCtx`, `TokCursor`, `TokSnap`) with zero module-level `Cell`s or global tables, so dropped cursors/closures are immediately reclaimed by GC and parse cost never grows with history.

## Verification

```sh
MACOSX_DEPLOYMENT_TARGET=14.0 sidra check
MACOSX_DEPLOYMENT_TARGET=14.0 sidra doc parsec
MACOSX_DEPLOYMENT_TARGET=14.0 sidra test
MACOSX_DEPLOYMENT_TARGET=14.0 sidra bench
```

## 纯 Sidra 工程铁律

- **纯 Sidra 铁律**：本仓库业务逻辑一律用纯 Sidra（`.sdr`）编写，只允许最小平台宿主胶水（如系统/Web/Metal/Audio API 桥接）；严禁绕道用 TS/JS/Swift/Python 等写业务逻辑。若 Sidra 语言或标准库对目标平台支持不足，优先补齐 Sidra 自身能力而非在下游绕道。
- **Verify 规范**：可判定不变量优先用 `sidra verify`（`verified def`）覆盖并接入热路径单一事实来源；严禁手写脱离生产迁移函数的独立纸面 `*_protocol.sdr` 模型。
