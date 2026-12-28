# Writing a Compiler in Go

An incremental compiler/transpiler written in Go for learning purposes. Each top-level directory is a self-contained snapshot of a compiler stage that progresses from a lexical scanner to a transpiler that reads `.aly` source files, emits Go code to `./bin/tmp.go`, and compiles it with `go build`.

> **Note:** The original README linked to Thorsten Ball's [*Writing a Compiler in Go*](https://www.amazon.com/Writing-Compiler-Go-Thorsten-Ball/dp/398201610X). This repository's implementation differs from the book's Monkey bytecode VM and instead follows a progressive stage-by-stage design that transpiles `.aly` programs directly to Go.

## Compiler Stages

Stages are listed in chronological order from git history:

| Stage | Description | Usage |
| --- | --- | --- |
| [`scanner/`](scanner/) | Lexical scanner/tokenizer for integer literals and `+`, `-`, `*`, `/` | `go run *.go example.aly` |
| [`parser/`](parser/) | Recursive-descent parser building an AST and evaluating arithmetic expressions (no precedence) | `go run *.go example.aly` |
| [`precedence/`](precedence/) | Adds precedence-climbing expression parsing (`OpPrecedence`) | `go run *.go example.aly` |
| [`go/`](go/) | Replaces AST evaluation with Go code generation and compiles via `go build` | `go run *.go example.aly ./bin/out` |
| [`statements/`](statements/) | Adds statement parsing and the `print` keyword | `go run *.go example.aly ./bin/out` |
| [`variables/`](variables/) | Adds a global symbol table, variable declarations (`v`), and assignment (`=`) | `go run *.go example.aly ./bin/out` |
| [`comparisons/`](comparisons/) | Adds comparison operators (`==`, `!=`, `<`, `>`, `<=`, `>=`) | `go run *.go example.aly ./bin/out` |
| [`conditions/`](conditions/) | Adds `{ ... }` blocks, renames `v` to `var`, and adds `if` / `else` | `go run *.go example.aly ./bin/out` |
| [`while_loops/`](while_loops/) | Adds `while` loops (emitted as Go `for <cond> { ... }`) | `go run *.go example.aly ./bin/out` |
| [`for_loops/`](for_loops/) | Adds `for` loops with `;` separators (emitted as Go `for` loops) | `go run *.go example.aly ./bin/out` |
| [`functions/`](functions/) | Adds `fn` function declarations (emitted as `var <name> func()` / `<name> = func() { ... }`) | `go run *.go example.aly ./bin/out` |

### Typical File Layout (Later Stages)

- `main.go` — CLI entry point, file I/O setup, and `compileFile` (`go build` wrapper)
- `global.go`, `token.go` — shared state, token/AST enums, and operator precedence table
- `scan.go` — lexer/scanner for `.aly` input
- `ast.go`, `expr.go` — AST node definitions and precedence-climbing expression parser
- `interpreter.go` (`parser`, `precedence`) / `compiler.go` (`go`+) — AST evaluator or Go code emitter
- `gen.go` — Go source code generation helpers
- `statements.go`, `declaration.go`, `symbols.go`, `misc.go` — statements, declarations, global symbol table, and block/token helpers (added in later stages)
- `example.aly` — sample input program for that stage

## Prerequisites

- [Go](https://go.dev/) installed and on `PATH` (verified with `go1.27.4`).
- There is no `go.mod` in this repository, so invoke `go run *.go` and `go vet *.go` from inside each stage directory rather than `go run .` or `go test ./...`.

## Running the Code

### Scanner, Parser, and Precedence Stages

These stages take a single input file and print tokens or evaluated AST results:

```bash
cd scanner
go run *.go example.aly
```

Replace `scanner` with `parser` or `precedence` to run those stages.

### Compiler (Go Codegen) Stages

Stages from `go/` through `functions/` take an input `.aly` file and an output binary path. They write generated Go code to `./bin/tmp.go` (creating `./bin/` automatically) and build it with `go build`:

```bash
cd for_loops
go run *.go example.aly ./bin/out
./bin/out
```

Inspect the generated Go code with:

```bash
cat ./bin/tmp.go
```

To run any stage cleanly without leaving generated `./bin/` files in the repo, remove `./bin` when done (or copy the repo to `/tmp` before running).

## Formatting

Check which files need formatting:

```bash
gofmt -l .
```

Preview formatting diffs without modifying files:

```bash
gofmt -d .
```

Format all Go source files in place:

```bash
gofmt -w .
```

## Testing and Verification

There are currently **no `*_test.go` unit tests** and **no `go.mod`** in this repository.

### Static Analysis (`go vet`)

Run `go vet` across every stage directory:

```bash
for d in scanner parser precedence go statements variables comparisons conditions while_loops for_loops functions; do
  echo "=== vet $d ==="
  (cd "$d" && go vet *.go)
done
```

### Smoke-Testing All Stages

Run the scanner/interpreter stages:

```bash
for d in scanner parser precedence; do
  echo "=== $d ==="
  (cd "$d" && go run *.go example.aly)
done
```

Build and run the compiler stages in a temporary copy (avoids leaving `./bin/` artifacts in the working tree):

```bash
rm -rf /tmp/wacg-test && cp -r . /tmp/wacg-test
for d in go statements variables comparisons conditions while_loops for_loops functions; do
  echo "=== $d ==="
  (cd "/tmp/wacg-test/$d" && go run *.go example.aly ./bin/out && ./bin/out)
done
rm -rf /tmp/wacg-test
```

## Known Quirks

- **Swapped comparison tokens:** In `scan.go` (`comparisons/` through `functions/`), `>` / `>=` are scanned as `T_GE` / `T_GT` and `<` / `<=` as `T_LE` / `T_LT` (reversed). For example, `z>x` emits `(z >= x)` and `i<3` emits `(i <= 3)`.
- **`functions/example.aly` build error:** Declares `fn function () { ... }` without calling it, so `go build` fails on the generated `bin/tmp.go` with `declared and not used: function`.
- **`compileFile` error handling:** Logs `"Successfully compiled"` even when `go build` fails, and then attempts to execute `<basename>/build.exe` (ignoring any error).
- **`go/` output formatting:** Emits `print("%d",v12)`, which prints a literal `%d` prefix (`%d26`).
- **Existing `go vet` warnings:** Reported in the repo as-is — wrong `%q` verb for `Column` (`int`) in `scan.go` (`scanner/`, `parser/`, `precedence/`, `go/`), non-constant format string in `log.Printf(string(output))` in `main.go` (`go/`+), and unreachable code after `break` in `scan.go` (`variables/`+).

## License

Released under [MIT](LICENSE).
