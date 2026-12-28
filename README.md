# ast-grep-rules

An opinionated set of [ast-grep](https://ast-grep.github.io/) rules for Rust, Cargo manifests, Clippy configuration, TypeScript, Svelte, HTML, Python, Django, Go, Swift, Pi extensions, and OpenCode plugins.

The rules catch API design problems, weak error handling, deprecated Svelte patterns, SwiftUI performance and accessibility mistakes, and code clutter. Pre-commit users can choose rules by language or run the whole set.

## Use with prek or pre-commit

Install [prek](https://prek.j178.dev/) (recommended for faster installs and runs) or [pre-commit](https://pre-commit.com/#install). Both use the same `.pre-commit-config.yaml`.

Choose `all` to run every rule:

```yaml
repos:
  - repo: https://github.com/joshuadavidthomas/ast-grep-rules
    rev: main
    hooks:
      - id: all
```

Set `rev` to a release tag when you want a fixed version. To select rule groups instead, list only the hooks the project needs:

```yaml
repos:
  - repo: https://github.com/joshuadavidthomas/ast-grep-rules
    rev: main
    hooks:
      - id: pi
      - id: opencode
```

| Hook | Files checked | Rules selected |
| --- | --- | --- |
| `all` | All text files | Every rule |
| `rust` | Rust | IDs starting with `rust-` |
| `cargo-workspace` | `Cargo.toml` manifests in a Cargo workspace | IDs starting with `cargo-workspace-` |
| `clippy` | `Cargo.toml`, `clippy.toml`, and `.clippy.toml` | IDs starting with `clippy-`, plus the `clippy.toml` file check |
| `typescript` | TypeScript and Svelte script blocks | IDs starting with `typescript-` |
| `pi` | TypeScript Pi extensions | IDs starting with `pi-` |
| `opencode` | TypeScript and TSX OpenCode plugins | IDs starting with `opencode-` |
| `svelte` | Svelte | IDs starting with `svelte-` |
| `html` | HTML | IDs starting with `html-` |
| `python` | Python | IDs starting with `python-` |
| `django` | Python | IDs starting with `django-` |
| `go` | Go | IDs starting with `go-` |
| `swift` | Swift | IDs starting with `swift-` |

Language hooks include the shared checks for that language because shared rule IDs carry the same language prefix. For example, `rust` includes `rust-no-code-barricade`. Django, Pi, and OpenCode use product prefixes so each framework or plugin ecosystem can run only its own rules. The `python` hook does not run the Django rules.

With prek, install the Git hook and prepare its environment up front:

```sh
prek install --prepare-hooks
prek run all --all-files
```

The equivalent pre-commit commands are:

```sh
pre-commit install --install-hooks
pre-commit run all --all-files
```

Preparing the hook downloads an isolated Node.js environment, ast-grep, and the Svelte and TOML parsers. Later runs reuse that environment. The project does not need Node.js or an `sgconfig.yml`.

Both tools scan tracked files. Add a new file to version control before expecting `--all-files` to include it. Every rule is an error, so any finding fails the hook. Keep a deliberate exception with a suppression comment, or turn the rule off for the whole project.

### Exclude files from a hook

Set `exclude` on a hook to skip files or directories before prek or pre-commit passes them to the scanner:

```yaml
repos:
  - repo: https://github.com/joshuadavidthomas/ast-grep-rules
    rev: main
    hooks:
      - id: all
        exclude: '^(generated/|vendor/|src/legacy\.rs$)'
```

This skips the root-level `generated/` and `vendor/` directories and the file `src/legacy.rs` for this hook only. To exclude those paths from every hook, put `exclude` at the top level of `.pre-commit-config.yaml` instead.

`exclude` and `files` use Python regular expressions, not globs. Use `files` to limit included paths, or `types`, `types_or`, and `exclude_types` to filter file types. See pre-commit's [file type filters](https://pre-commit.com/#filtering-files-with-types) and [regular expression reference](https://pre-commit.com/#regular-expressions).

Use the hook's `exclude` rather than `.ignore`, `.gitignore`, or ast-grep's `--globs` for these exclusions. The hooks pass filenames explicitly, and those ast-grep filters apply to directory traversal, not explicitly passed files. See [directory scan exclusions](#exclude-files-from-a-directory-scan) for direct command use.

### Suppress a finding

Put an `ast-grep-ignore` comment that names the rule on the line above the finding, and say why in a comment above it:

```rust
// The FFI layout needs a named field.
// ast-grep-ignore: rust-no-single-field-struct
struct Handle { raw: *mut c_void }
```

Write the directive in the file's own comment syntax: `//` in Rust, TypeScript, Go, Swift, and Svelte scripts; `#` in Python and TOML; `<!-- -->` in HTML and Svelte markup. In a Cargo or Clippy manifest the finding is on a table header such as `[package]` or `[lints.clippy]`, so put the comment above that header:

```toml
# Generated bindings; lints are owned upstream.
# ast-grep-ignore: clippy-require-lints
[package]
name = "bindings"
```

- Name each rule. Separate several with commas, as in `ast-grep-ignore: rule-a, rule-b`. A bare `ast-grep-ignore` hides every rule on that line.
- The directive may also sit at the end of the line it suppresses.
- In Rust, outer attributes (`#[derive(...)]`) and doc comments sit before the item node, so place item-level directives directly above the `struct`, `enum`, `impl`, or `fn` line rather than above its attributes.
- These comments silence only this rule set. Clippy and the compiler ignore them; suppress their lints in Rust with `#[expect(..., reason = "...")]`.

### Suppress rules for a whole file

Put the directive on the very first line and leave the second line empty. Put the reason after that blank line:

```rust
// ast-grep-ignore: rust-no-single-field-struct, rust-no-bool-field

// Generated bindings; field shapes come from the upstream schema.
struct Handle { raw: u64 }
struct Flags { enabled: bool, count: u32 }
```

Both named rules are suppressed throughout the file. Other rules still run. Use the file's own comment syntax, as with [individual findings](#suppress-a-finding).

To suppress every rule, use a bare directive on line 1, again followed by an empty line:

```rust
// ast-grep-ignore

// Generated code; lint fixes belong in the generator.
struct Handle { raw: u64 }
```

Do not put a license, shebang, or explanation before the directive. Without the empty second line, the directive suppresses only the following line, not the whole file. See ast-grep's [file-level suppression reference](https://ast-grep.github.io/guide/project/severity.html#file-level-suppression).

Suppression comments do not disable the `clippy` hook's extra check for a missing or empty `clippy.toml`. That check runs outside ast-grep. To skip a manifest entirely, use the hook's `exclude`.

### Check suppression comments

To fail on blanket and stale suppressions, add ast-grep's hygiene checks to the `all` hook:

```yaml
      - id: all
        args:
          - --error=no-suppress-all
          - --error=unused-suppression
```

`--error=no-suppress-all` rejects bare directives for both individual lines and whole files. Use named rules for deliberate exceptions.

`--error=no-suppress-all` works with any hook. Use `--error=unused-suppression` only with `all`: a language hook runs a subset of the rules, so it reports a comment for a rule it skipped as unused.

### Turn off rules

Pass ast-grep's `--off` option once for each rule:

```yaml
repos:
  - repo: https://github.com/joshuadavidthomas/ast-grep-rules
    rev: main
    hooks:
      - id: rust
        args:
          - --off=rust-no-single-field-struct
          - --off=rust-no-bool-literal-argument
```

## Use as a Node.js command

Install the tagged Git package in a project that uses Node.js 22, 24, or 26:

```sh
npm install --save-dev "github:joshuadavidthomas/ast-grep-rules#v0.14.0"
npx ast-grep-rules .
```

The command uses its packaged rules and configuration. Pass any [`ast-grep scan`](https://ast-grep.github.io/reference/cli/scan.html) options after the command.

### Exclude files from a directory scan

For a direct directory scan, pass a negative glob to exclude paths:

```sh
npx ast-grep-rules . --globs '!generated/**' --globs '!vendor/**'
```

These patterns use gitignore-style globs, not pre-commit's regular expressions. Quote the patterns so the shell passes them unchanged. If several globs match, the last takes precedence.

Directory scans also respect `.ignore`, `.gitignore`, Git's `.git/info/exclude`, and global Git ignore settings. Use `.ignore` for scanner exclusions without changing Git's ignore settings. The `--no-ignore` options can override these defaults. See the [ast-grep scan reference](https://ast-grep.github.io/reference/cli/scan.html).

These exclusions do not filter explicitly passed filenames. For example, `npx ast-grep-rules generated/bindings.rs` still scans that file even when `.ignore` or a negative glob excludes it. Use [hook exclusions](#exclude-files-from-a-hook) with prek or pre-commit, or a [whole-file suppression](#suppress-rules-for-a-whole-file).

If you maintain rule definitions, ast-grep also supports per-rule `files` and `ignores` glob lists in the rule YAML. These limit where that rule applies, not where other rules run. See the [rule path filters](https://ast-grep.github.io/guide/project/lint-rule.html#files-ignores). The packaged command uses this repository's rules and configuration, so a consumer's local `sgconfig.yml` does not change those definitions.

## Run from this repository

Install a [maintained Node.js release](https://nodejs.org/en/about/previous-releases) (22, 24, or 26) and [just](https://just.systems/), then install the pinned ast-grep CLI and the Svelte and TOML parsers:

```sh
npm install
```

Scan a project:

```sh
just scan /path/to/project
```

`just scan` also reports blanket suppressions and stale suppression comments. To run the rule tests:

```sh
just test
```

Install [uv](https://docs.astral.sh/uv/) only if you need to audit the GitHub Actions workflows with Zizmor:

```sh
just lint
```

## Rule reference

All rules link to their definitions. Most definitions include a `note` with exceptions and replacement advice.

### Common

| Rule | Language | Severity | Reports |
| --- | --- | --- | --- |
| [`rust-no-code-barricade`](rules/common-no-code-barricade.yml) | Rust | error | Decorative divider comments made from repeated punctuation. Skips box-drawing-only line comments with corners or junctions, such as `────────┬───────` or `┌──────────┐`. Use a plain section comment or split the file. |
| [`typescript-no-code-barricade`](rules/common-no-code-barricade.yml) | TypeScript | error | Decorative divider comments made from repeated punctuation. Use a plain section comment or split the file. |
| [`html-no-code-barricade`](rules/common-no-code-barricade.yml) | HTML | error | Decorative divider comments made from repeated punctuation. Use a plain section comment or split the file. |
| [`svelte-no-code-barricade`](rules/common-no-code-barricade.yml) | Svelte | error | Decorative divider comments in Svelte templates. Use a plain section comment or split the file. |
| [`python-no-code-barricade`](rules/common-no-code-barricade.yml) | Python | error | Decorative divider comments made from repeated punctuation. Use a plain section comment or split the file. |
| [`go-no-code-barricade`](rules/common-no-code-barricade.yml) | Go | error | Decorative divider comments made from repeated punctuation. Use a plain section comment or split the file. |
| [`swift-no-code-barricade`](rules/common-no-code-barricade.yml) | Swift | error | Decorative divider comments made from repeated punctuation. Use `// MARK: - Section` or split the file. |

### Rust

These rules target patterns that rustc and Clippy do not report. A few overlap with off-by-default Clippy lints but match differently:

- `rust-no-dropped-error-source` also reports `.ok().ok_or(...)` and stringifying the source error inside `map_err` (via `.to_string()`, `ToString::to_string`, or `format!`), which `clippy::map_err_ignore` misses.
- `rust-no-panicking-fallback`, `rust-no-panicking-let-else`, and `rust-no-panicking-match-arm` report only a panic that stands in for handling a failed value, and skip tests. `clippy::panic` and related lints report every panic, and `clippy::match_wild_err_arm` covers only `Err(_)` arms.
- `rust-no-bool-field` reports a single stored bool, including enum variant fields, `AtomicBool`, `Option<bool>`, `Vec<bool>`, and `Cell<bool>`. `clippy::struct_excessive_bools` counts only plain `bool` fields in structs and reports a struct only when it has more than `max-struct-bools` of them (default 3).
- `rust-no-bool-parameter` reports a single `bool`, `&bool`, or `Option<bool>` parameter. `clippy::fn_params_excessive_bools` counts only plain `bool` parameters and reports a function only when it has more than `max-fn-params-bools` of them (default 3; set it to 0 to report any).

| Rule | Severity | Reports |
| --- | --- | --- |
| [`rust-no-anyhow-in-public-api`](rules/rust-no-anyhow-in-public-api.yml) | error | Visible functions, trait methods, and type aliases that expose `anyhow`. Return an error type callers can inspect. |
| [`rust-no-bool-field`](rules/rust-no-bool-field.yml) | error | `bool`, `AtomicBool`, `Cell<bool>`, `Vec<bool>`, and `Option<bool>` in struct fields and enum variants. Name the states with an enum or fold the flag into the field it depends on. Skips tests and single-`bool` variant payloads such as `Bool(bool)`. |
| [`rust-no-bool-literal-argument`](rules/rust-no-bool-literal-argument.yml) | error | Bare `true` or `false` call arguments, such as `x11_zoom(&s, false, true)`. Skips calls that wrap or store a value (`Some`, `Ok`, `Err`, single-argument `new`, `store`, `insert`, `map_or`, and others), single-argument method calls such as `set_hidden(true)`, and tests. |
| [`rust-no-bool-parameter`](rules/rust-no-bool-parameter.yml) | error | `bool`, `&bool`, and `Option<bool>` parameters in every function and trait method, private ones included. Skips `impl Trait for Type` methods, closure predicates such as `impl Fn(u32) -> bool`, and tests. Take a named enum or split the function. |
| [`rust-no-bool-tuple`](rules/rust-no-bool-tuple.yml) | error | Tuple types with a `bool` element, such as `-> (bool, bool)` or `Vec<(Read, OwnedFd, bool)>`. Use a named struct or enum. Skips tests. |
| [`rust-no-deny-warnings`](rules/rust-no-deny-warnings.yml) | error | `#![deny(warnings)]`, which can break a build when a compiler or dependency adds a warning. Set explicit lint levels instead. |
| [`rust-no-deref-polymorphism`](rules/rust-no-deref-polymorphism.yml) | error | `Deref` implementations used for API forwarding. Reserve `Deref` for smart pointers and expose methods on other types. |
| [`rust-no-dropped-error-source`](rules/rust-no-dropped-error-source.yml) | error | `map_err(\|_\| Error::Variant)`, `.ok().ok_or(...)`, and `map_err` closures or `ToString::to_string` calls that stringify the source error instead of carrying it. Carry the typed source error in the new error instead. |
| [`rust-no-fallible-bool-return`](rules/rust-no-fallible-bool-return.yml) | error | Functions that return `Result<bool>` or `Option<bool>`. Return an enum that names each outcome. Skips trait impls and tests. |
| [`rust-no-get-prefix-accessor`](rules/rust-no-get-prefix-accessor.yml) | error | Visible `get_*(&self)` getter methods that return an infallible value. Omit the `get_` prefix (e.g., `name(&self)`). Skips trait impls, async methods, methods taking extra parameters, `Option`/`Result` returns, and tests. |
| [`rust-no-indexed-array-rebuild`](rules/rust-no-indexed-array-rebuild.yml) | error | `[bytes[0], bytes[1], ...]` array literals that index the same slice element by element. Take the chunk with `split_first_chunk` or `try_into` instead. |
| [`rust-no-panicking-fallback`](rules/rust-no-panicking-fallback.yml) | error | `unwrap_or_else` and `map_or_else` fallbacks that end in `panic!`, `unreachable!`, `todo!`, or `unimplemented!`, not value-producing macros such as `json!`. Handle the failed or absent value instead. Skips test files and `#[cfg(test)]` items. |
| [`rust-no-panicking-let-else`](rules/rust-no-panicking-let-else.yml) | error | `let`-`else` branches that end in a panic or another diverging macro. Return, break, continue, or model the failed pattern. Skips test files and `#[cfg(test)]` items. |
| [`rust-no-panicking-match-arm`](rules/rust-no-panicking-match-arm.yml) | error | Match arms that end in a panic or another diverging macro. Return, propagate, or give the arm a real value. Skips test files and `#[cfg(test)]` items. |
| [`rust-no-public-struct-fields`](rules/rust-no-public-struct-fields.yml) | error | Visible structs with any visible field. Keep fields private for invariants, read-only outputs, or hidden representation; suppress once directly above `pub struct` for genuine passive data. Skips tests. |
| [`rust-no-public-tuple-newtype-field`](rules/rust-no-public-tuple-newtype-field.yml) | error | Visible tuple-newtype fields. Keep the field private and expose chosen constructors or accessors. |
| [`rust-no-rc-refcell`](rules/rust-no-rc-refcell.yml) | error | `Rc<RefCell<...>>` types and `Rc::new(RefCell::new(...))` calls. Restructure ownership, pass `&mut`, or use an arena/index instead. Skips tests. |
| [`rust-no-single-field-struct`](rules/rust-no-single-field-struct.yml) | error | Named-field structs with one field. Use a tuple newtype unless an external schema or FFI needs the field name. |
| [`rust-no-single-member-enum`](rules/rust-no-single-member-enum.yml) | error | Enums with one variant, except `#[non_exhaustive]` enums. Use a struct or newtype, or add the missing variants. |
| [`rust-no-status-plus-option-struct`](rules/rust-no-status-plus-option-struct.yml) | error | Structs pairing a `*Status` or `*Kind` tag field with two or more `Option<...>` fields. Move variant-specific data into an enum. Skips tests. |
| [`rust-no-string-error-variant`](rules/rust-no-string-error-variant.yml) | error | Bare `String` tuple payloads and single-`String` struct variants in enums named `Error` or ending in `Error`. Keep multi-field structured variants or source errors. |
| [`rust-no-string-result-error`](rules/rust-no-string-result-error.yml) | error | `Result<..., String>` types in return types, fields, type aliases, and trait methods. Return a typed error enum instead. Skips trait impls and tests. |
| [`rust-no-trivial-whitespace-helper`](rules/rust-no-trivial-whitespace-helper.yml) | error | Local helpers that only wrap standard whitespace checks. Inline the check or name the domain policy it implements. |
| [`rust-no-unit-struct-impl-namespace`](rules/rust-no-unit-struct-impl-namespace.yml) | error | Inherent `impl` blocks on unit structs containing only associated functions with no `self` method, constructor returning `Self` or the struct type, or trait impl. Use a module with free functions instead. Skips tests. |
| [`rust-no-validate-returning-unit`](rules/rust-no-validate-returning-unit.yml) | error | `validate` and `validate_*` functions returning `Result<(), ...>`. Parse and return a validated domain type instead. Skips trait impls and tests. |
| [`rust-require-thiserror-error-enum`](rules/rust-require-thiserror-error-enum.yml) | error | Error enums without a `thiserror::Error` derive. Derive it instead of hand-writing error behavior. |

### Cargo

The `cargo-workspace` rules check member crate manifests in a Cargo workspace. A `Cargo.toml` with a `[workspace]` or `[workspace.*]` table is the workspace root and is skipped; every other `Cargo.toml` is treated as a member. A standalone crate that is not part of a workspace has no root to inherit from, so leave out the `cargo-workspace` hook, or pass `--off` for both rules when it runs `all`.

| Rule | Severity | Reports |
| --- | --- | --- |
| [`cargo-workspace-require-dependency`](rules/cargo-workspace-require-dependency.yml) | error | Entries in `[dependencies]`, `[dev-dependencies]`, `[build-dependencies]`, and their `[target.'cfg(...)'.*]` forms that give a version, `path`, or `git` source instead of `workspace = true`. Declare the dependency in the root `[workspace.dependencies]`. `features`, `optional`, and `default-features` may sit next to `workspace = true`. |
| [`cargo-workspace-require-package-field`](rules/cargo-workspace-require-package-field.yml) | error | `[package]` `edition`, `rust-version`, `license`, or `repository` set to a value instead of `.workspace = true`. Set it in the root `[workspace.package]`. `version` is not checked. |

The wrapper registers [`tree-sitter-toml`](https://github.com/tree-sitter-grammars/tree-sitter-toml) as an ast-grep custom language for `.toml` files. Its prebuilt parsers cover the same targets as the Svelte parser below.

### Clippy

These rules hold every crate to one Clippy setup: a set of pedantic and restriction lints enabled in `Cargo.toml`, and the `clippy.toml` settings that relax them for tests, consts, and comments above attributes or statements. They work for single crates and workspaces. A workspace sets the lints once in the root `[workspace.lints.clippy]` and each member inherits them with `[lints] workspace = true`. Cargo cannot hold the `clippy.toml` settings; Clippy reads them only from `clippy.toml` or `.clippy.toml`, starting in the crate directory and walking up, so one file at the workspace root covers every member.

| Rule | Severity | Reports |
| --- | --- | --- |
| [`clippy-require-lints`](rules/clippy-require-lints.yml) | error | A `[package]` with neither `[lints] workspace = true` nor a `[lints.clippy]` table. `[workspace.lints]` reaches only packages that opt in, including the workspace root's own package. |
| [`clippy-require-pedantic`](rules/clippy-require-pedantic.yml) | error | A `[lints.clippy]` or `[workspace.lints.clippy]` table without `pedantic = { level = "warn", priority = -1 }`. `deny` and `forbid` also pass. |
| [`clippy-require-allow-attributes`](rules/clippy-require-allow-attributes.yml) | error | A `[lints.clippy]` or `[workspace.lints.clippy]` table without `allow_attributes = "warn"`, so suppressions use `#[expect]`, which warns once the suppressed lint stops firing. `deny` and `forbid` also pass. |
| [`clippy-require-allow-attributes-without-reason`](rules/clippy-require-allow-attributes-without-reason.yml) | error | A `[lints.clippy]` or `[workspace.lints.clippy]` table without `allow_attributes_without_reason = "warn"`, so every `#[allow]` must say why with `reason = "..."`. `deny` and `forbid` also pass. |
| [`clippy-require-clone-on-ref-ptr`](rules/clippy-require-clone-on-ref-ptr.yml) | error | A `[lints.clippy]` or `[workspace.lints.clippy]` table without `clone_on_ref_ptr = "warn"`. `deny` and `forbid` also pass. |
| [`clippy-require-dbg-macro`](rules/clippy-require-dbg-macro.yml) | error | A `[lints.clippy]` or `[workspace.lints.clippy]` table without `dbg_macro = "warn"`. `deny` and `forbid` also pass. |
| [`clippy-require-expect-used`](rules/clippy-require-expect-used.yml) | error | A `[lints.clippy]` or `[workspace.lints.clippy]` table without `expect_used = "warn"`. `deny` and `forbid` also pass. |
| [`clippy-require-get-unwrap`](rules/clippy-require-get-unwrap.yml) | error | A `[lints.clippy]` or `[workspace.lints.clippy]` table without `get_unwrap = "warn"`. `deny` and `forbid` also pass. |
| [`clippy-require-let-underscore-must-use`](rules/clippy-require-let-underscore-must-use.yml) | error | A `[lints.clippy]` or `[workspace.lints.clippy]` table without `let_underscore_must_use = "warn"`. `deny` and `forbid` also pass. |
| [`clippy-require-map-err-ignore`](rules/clippy-require-map-err-ignore.yml) | error | A `[lints.clippy]` or `[workspace.lints.clippy]` table without `map_err_ignore = "warn"`. `deny` and `forbid` also pass. |
| [`clippy-require-mem-forget`](rules/clippy-require-mem-forget.yml) | error | A `[lints.clippy]` or `[workspace.lints.clippy]` table without `mem_forget = "warn"`. `deny` and `forbid` also pass. |
| [`clippy-require-mod-module-files`](rules/clippy-require-mod-module-files.yml) | error | A `[lints.clippy]` or `[workspace.lints.clippy]` table without `mod_module_files = "warn"`. `deny` and `forbid` also pass. |
| [`clippy-require-multiple-unsafe-ops-per-block`](rules/clippy-require-multiple-unsafe-ops-per-block.yml) | error | A `[lints.clippy]` or `[workspace.lints.clippy]` table without `multiple_unsafe_ops_per_block = "warn"`. `deny` and `forbid` also pass. |
| [`clippy-require-panic-in-result-fn`](rules/clippy-require-panic-in-result-fn.yml) | error | A `[lints.clippy]` or `[workspace.lints.clippy]` table without `panic_in_result_fn = "warn"`. `deny` and `forbid` also pass. |
| [`clippy-require-todo`](rules/clippy-require-todo.yml) | error | A `[lints.clippy]` or `[workspace.lints.clippy]` table without `todo = "warn"`. `deny` and `forbid` also pass. |
| [`clippy-require-undocumented-unsafe-blocks`](rules/clippy-require-undocumented-unsafe-blocks.yml) | error | A `[lints.clippy]` or `[workspace.lints.clippy]` table without `undocumented_unsafe_blocks = "warn"`. `deny` and `forbid` also pass. |
| [`clippy-require-unimplemented`](rules/clippy-require-unimplemented.yml) | error | A `[lints.clippy]` or `[workspace.lints.clippy]` table without `unimplemented = "warn"`. `deny` and `forbid` also pass. |
| [`clippy-require-unreachable`](rules/clippy-require-unreachable.yml) | error | A `[lints.clippy]` or `[workspace.lints.clippy]` table without `unreachable = "warn"`. `deny` and `forbid` also pass. |
| [`clippy-require-unused-result-ok`](rules/clippy-require-unused-result-ok.yml) | error | A `[lints.clippy]` or `[workspace.lints.clippy]` table without `unused_result_ok = "warn"`. `deny` and `forbid` also pass. |
| [`clippy-require-unwrap-in-result`](rules/clippy-require-unwrap-in-result.yml) | error | A `[lints.clippy]` or `[workspace.lints.clippy]` table without `unwrap_in_result = "warn"`. `deny` and `forbid` also pass. |
| [`clippy-require-unwrap-used`](rules/clippy-require-unwrap-used.yml) | error | A `[lints.clippy]` or `[workspace.lints.clippy]` table without `unwrap_used = "warn"`. `deny` and `forbid` also pass. |
| [`clippy-require-wildcard-enum-match-arm`](rules/clippy-require-wildcard-enum-match-arm.yml) | error | A `[lints.clippy]` or `[workspace.lints.clippy]` table without `wildcard_enum_match_arm = "warn"`. `deny` and `forbid` also pass. |
| [`clippy-require-accept-comment-above-attributes`](rules/clippy-require-accept-comment-above-attributes.yml) | error | A `clippy.toml` or `.clippy.toml` without `accept-comment-above-attributes = true`. |
| [`clippy-require-accept-comment-above-statement`](rules/clippy-require-accept-comment-above-statement.yml) | error | A `clippy.toml` or `.clippy.toml` without `accept-comment-above-statement = true`. |
| [`clippy-require-allow-expect-in-consts`](rules/clippy-require-allow-expect-in-consts.yml) | error | A `clippy.toml` or `.clippy.toml` without `allow-expect-in-consts = true`. |
| [`clippy-require-allow-expect-in-tests`](rules/clippy-require-allow-expect-in-tests.yml) | error | A `clippy.toml` or `.clippy.toml` without `allow-expect-in-tests = true`. |
| [`clippy-require-allow-unwrap-in-consts`](rules/clippy-require-allow-unwrap-in-consts.yml) | error | A `clippy.toml` or `.clippy.toml` without `allow-unwrap-in-consts = true`. |
| `clippy-require-config-file` | error | A `Cargo.toml` with no `clippy.toml` or `.clippy.toml` in its directory or a parent, or whose nearest one is blank. Only the `clippy` hook runs this check, through the wrapper's `--require-clippy-config` option, because ast-grep cannot report a file that does not exist. |

The per-lint and per-setting rules are separate so a project can turn off one with `--off`. The `clippy` hook checks only the files pre-commit passes it, so deleting a `clippy.toml` without touching a `Cargo.toml` is caught on the next `--all-files` run, not in that commit.

### TypeScript

| Rule | Severity | Reports |
| --- | --- | --- |
| [`typescript-no-boolean-number-coercion`](rules/typescript-no-boolean-number-coercion.yml) | error | `Number(...)` calls on syntactically boolean expressions such as `Number(!!a.outcome)` or `Number(a !== b)`. Branch explicitly instead. |
| [`typescript-no-boolean-number-coercion-tsx`](rules/typescript-no-boolean-number-coercion.yml) | error | The same boolean-to-number coercion check for TSX modules. |
| [`typescript-no-chained-type-assertions`](rules/typescript-no-chained-type-assertions.yml) | error | Nested `as` or angle-bracket assertions, except chains made only of `const`. Keep the original type or parse unknown input at its boundary. |
| [`typescript-no-conditional-empty-object-spread`](rules/typescript-no-conditional-empty-object-spread.yml) | error | Object spreads that use `{}` on one side of a ternary to omit a field. Write the property or build the object in later statements. |
| [`typescript-no-from-entries-assertion`](rules/typescript-no-from-entries-assertion.yml) | error | `Object.fromEntries(Object.entries(...))` combined with an `as` or angle-bracket type assertion, which erases type checking on the rebuilt object. Build the typed object explicitly instead. |
| [`typescript-no-from-entries-assertion-tsx`](rules/typescript-no-from-entries-assertion.yml) | error | The same `Object.fromEntries` type-assertion check for TSX modules. |
| [`typescript-no-generic-error-message-helper`](rules/typescript-no-generic-error-message-helper.yml) | error | Helpers that reduce an unknown error to `error.message` or `String(error)`. Preserve the original error and write separate user-facing text. |
| [`typescript-no-hand-rolled-object-type-guard`](rules/typescript-no-hand-rolled-object-type-guard.yml) | error | Object type predicates that rely on `typeof value === "object"` or `Object(value) === value`. Parse the expected shape with a schema validator. |
| [`typescript-no-hand-rolled-object-type-guard-tsx`](rules/typescript-no-hand-rolled-object-type-guard.yml) | error | The same hand-rolled object type guard check for TSX modules. |
| [`typescript-no-index-plus-one-fallback`](rules/typescript-no-index-plus-one-fallback.yml) | error | `indexOf`, `lastIndexOf`, `findIndex`, or `findLastIndex` combined with `+ 1 \|\| fallback` to treat `-1` as falsy. Check `index >= 0` explicitly. |
| [`typescript-no-index-plus-one-fallback-tsx`](rules/typescript-no-index-plus-one-fallback.yml) | error | The same `index + 1 \|\| fallback` check for TSX modules. |
| [`typescript-no-json-stringify-equality`](rules/typescript-no-json-stringify-equality.yml) | error | Equality comparisons between two `JSON.stringify(...)` calls. Compare fields directly or use a deep-equality helper. |
| [`typescript-no-json-stringify-equality-tsx`](rules/typescript-no-json-stringify-equality.yml) | error | The same `JSON.stringify` equality check for TSX modules. |
| [`typescript-no-jsx-index-key`](rules/typescript-no-jsx-index-key.yml) | error | JSX `key` attributes set to the array index parameter of `.map()` or `.flatMap()` (directly, via `String(i)`, or as the sole substitution in a template literal). Identify items by a stable key from the element. |
| [`typescript-no-known-value-widening`](rules/typescript-no-known-value-widening.yml) | error | A written literal, array, object, or function given an explicit `unknown`, `object`, `Record`, or anonymous object type. Keep inference, use `satisfies`, or name the owner type. |
| [`typescript-no-logical-and-side-effect`](rules/typescript-no-logical-and-side-effect.yml) | error | Standalone `&&` / `\|\|` expression statements, `.forEach()` short-circuit arrows, and expression-body arrows using `&&` for mutating calls or assignments. Use an `if` statement instead. |
| [`typescript-no-logical-and-side-effect-tsx`](rules/typescript-no-logical-and-side-effect.yml) | error | The same logical-operator side-effect check for TSX modules, keeping JSX `{cond && <Item />}` rendering allowed. |
| [`typescript-no-multi-declarator`](rules/typescript-no-multi-declarator.yml) | error | Comma-separated multi-variable declarations such as `let a = 1, b = 2;`. Skips `for` loop initializers. Write one declaration per variable. |
| [`typescript-no-multi-declarator-tsx`](rules/typescript-no-multi-declarator.yml) | error | The same multi-declarator check for TSX modules. |
| [`typescript-no-mutation-in-array-callback`](rules/typescript-no-mutation-in-array-callback.yml) | error | Assignments, compound assignments, and `++`/`--` inside expression-body callbacks or `return` expressions of `.filter()`, `.map()`, `.some()`, `.every()`, `.find()`, `.findIndex()`, `.findLast()`, `.findLastIndex()`, or `.flatMap()`. Use a loop instead. |
| [`typescript-no-mutation-in-array-callback-tsx`](rules/typescript-no-mutation-in-array-callback.yml) | error | The same array-callback mutation check for TSX modules, skipping nested event handlers. |
| [`typescript-no-nested-ternary`](rules/typescript-no-nested-ternary.yml) | error | Nested and chained ternary expressions. Use `if`/`else` statements or a helper function instead. |
| [`typescript-no-nested-ternary-tsx`](rules/typescript-no-nested-ternary.yml) | error | The same nested ternary check for TSX modules, keeping independent ternaries inside JSX element attributes allowed. |
| [`typescript-no-object-parameters`](rules/typescript-no-object-parameters.yml) | error | Function parameters typed as `object`. Use the owner type or parse the input at its boundary. |
| [`typescript-no-record-string-unknown`](rules/typescript-no-record-string-unknown.yml) | error | Dictionary types whose value is `unknown`, `any`, `object`, or `{}`, including index signatures, `Readonly`/`NonNullable` wrappers, and `z.record(..., z.unknown() \| z.any())`. Declare the actual value type, or keep the input `unknown` and parse it at the boundary. |
| [`typescript-no-record-string-unknown-tsx`](rules/typescript-no-record-string-unknown.yml) | error | The same dictionary-hole check for TSX modules. |
| [`typescript-no-runtime-typeof`](rules/typescript-no-runtime-typeof.yml) | error | Runtime `typeof`, `Object(x) === x` boxing, and `.constructor === String\|Number\|Boolean\|Object\|...` checks. Parse the value into a domain type at the I/O boundary. |
| [`typescript-no-runtime-typeof-tsx`](rules/typescript-no-runtime-typeof.yml) | error | The same runtime `typeof`, boxing, and `.constructor` check for TSX modules. |
| [`typescript-no-shape-in-symbol-names`](rules/typescript-no-shape-in-symbol-names.yml) | error | The word `shape` in a TypeScript identifier, except member property accesses such as `Schema.shape`. Name the owner type or the parsed domain value. |
| [`typescript-no-shape-in-symbol-names-tsx`](rules/typescript-no-shape-in-symbol-names.yml) | error | The same `shape` name check for TSX identifiers, also skipping JSX attribute names such as `<Button shape="square" />`. |
| [`typescript-no-silent-catch`](rules/typescript-no-silent-catch.yml) | error | `.catch()` callbacks with no parameters or an ignored `_`-prefixed parameter that swallow every error. Inspect the error and rethrow unexpected failures. |
| [`typescript-no-silent-catch-tsx`](rules/typescript-no-silent-catch.yml) | error | The same silent `.catch()` check for TSX modules. |
| [`typescript-no-sort-for-extremum`](rules/typescript-no-sort-for-extremum.yml) | error | Zero-argument `.sort()` or `.toSorted()` immediately followed by `.at(-1)`, `.at(0)`, or `[0]`. Compute the min or max with `.reduce()`, `Math.min`/`Math.max`, or a helper instead. |
| [`typescript-no-sort-for-extremum-tsx`](rules/typescript-no-sort-for-extremum.yml) | error | The same `.sort()`-for-extremum check for TSX modules. |
| [`typescript-no-sparse-array-destructuring`](rules/typescript-no-sparse-array-destructuring.yml) | error | Array destructuring patterns with two or more skipped comma holes. Index the array explicitly or destructure an object. |
| [`typescript-no-sparse-array-destructuring-tsx`](rules/typescript-no-sparse-array-destructuring.yml) | error | The same sparse array destructuring check for TSX modules. |
| [`typescript-no-string-literal-split`](rules/typescript-no-string-literal-split.yml) | error | Calling `.split(...)` on a static string or non-interpolated template literal. Write an array or object literal instead. |
| [`typescript-no-string-literal-split-tsx`](rules/typescript-no-string-literal-split.yml) | error | The same string-literal `.split(...)` check for TSX modules. |
| [`typescript-no-tuple-packed-declarations`](rules/typescript-no-tuple-packed-declarations.yml) | error | Array destructuring declarations initialized from an array literal without spreads, such as `const [a, b] = [exprA, exprB]`. Declare each variable separately. |
| [`typescript-no-tuple-packed-declarations-tsx`](rules/typescript-no-tuple-packed-declarations.yml) | error | The same tuple-packed declaration check for TSX modules. |
| [`typescript-no-unary-plus`](rules/typescript-no-unary-plus.yml) | error | Unary `+` coercion on non-numeric-literal expressions. Use `Number(...)` or `.getTime()` instead. |
| [`typescript-no-unary-plus-tsx`](rules/typescript-no-unary-plus.yml) | error | The same unary `+` coercion check for TSX modules. |
| [`typescript-no-unknown-parameters`](rules/typescript-no-unknown-parameters.yml) | error | Parameters typed as `unknown` or `Type[string]` (including unions), except a parameter named `cause`. Give the input a named contract or parse it at the I/O boundary. |
| [`typescript-no-unknown-parameters-tsx`](rules/typescript-no-unknown-parameters.yml) | error | The same `unknown` and `Type[string]` parameter check for TSX modules. |
| [`typescript-no-unknown-type-aliases`](rules/typescript-no-unknown-type-aliases.yml) | error | Type aliases that only rename `unknown`. Keep `unknown` visible or replace it with the parsed owner type. |
| [`typescript-no-unparenthesized-spread-ternary`](rules/typescript-no-unparenthesized-spread-ternary.yml) | error | Spread elements applied directly to an unparenthesized ternary expression (`...cond ? a : b`). Parenthesize the ternary or build the collection in separate statements. |
| [`typescript-no-unparenthesized-spread-ternary-tsx`](rules/typescript-no-unparenthesized-spread-ternary.yml) | error | The same unparenthesized spread-ternary check for TSX modules. |
| [`typescript-no-widen-then-assert`](rules/typescript-no-widen-then-assert.yml) | error | A local `const` widened to `unknown`, `any`, `object`, or `Record<..., unknown>` and later asserted to a narrower type. Keep the precise type, or parse unknown input once at the boundary. |

### Swift

These rules target SwiftUI mistakes that compile cleanly, drawn from the [SwiftUI Pro](https://github.com/twostraws/SwiftUI-Agent-Skill) and [SwiftUI performance audit](https://github.com/Dimillian/Skills) agent skills. They need no iOS SDK, so they run where a compiler cannot report anything. The compiler never warns about the soft-deprecated APIs (`NavigationView`, `foregroundColor()`, `cornerRadius()`), and it warns about `onChange(of:perform:)` only in a macOS build that targets iOS 17 or later.

A few rules overlap with [SwiftLint](https://github.com/realm/SwiftLint) but match differently:

- `swift-no-on-tap-gesture` reports every `onTapGesture` that does not read the tap count or location, and asks for a `Button`. SwiftLint's `accessibility_trait_for_button` accepts a tap gesture that adds the `.isButton` or `.isLink` trait.
- `swift-no-icon-only-button` reports only `Button` and `Menu` labels made of a single `Image`. SwiftLint's opt-in `accessibility_label_for_image` reports any image without a label or a decorative marker.

| Rule | Severity | Reports |
| --- | --- | --- |
| [`swift-no-any-view`](rules/swift-no-any-view.yml) | error | `AnyView(...)`, which hides the view type from SwiftUI's diffing. Return `some View` from a `@ViewBuilder`, use `Group`, or make the container generic. |
| [`swift-no-corner-radius-modifier`](rules/swift-no-corner-radius-modifier.yml) | error | The soft-deprecated `cornerRadius()` modifier. Use `clipShape(.rect(cornerRadius:))`. |
| [`swift-no-eager-stack-in-scroll-view`](rules/swift-no-eager-stack-in-scroll-view.yml) | error | A `VStack` or `HStack` directly inside a `ScrollView` that contains a `ForEach`. Use `LazyVStack`, `LazyHStack`, or `List`. |
| [`swift-no-foreground-color`](rules/swift-no-foreground-color.yml) | error | The soft-deprecated `foregroundColor()` modifier. Use `foregroundStyle()`. |
| [`swift-no-formatter-in-view-body`](rules/swift-no-formatter-in-view-body.yml) | error | Foundation formatters such as `DateFormatter()` created inside `body` or another `some View` builder. Use `Text(value, format:)` or a shared formatter. |
| [`swift-no-icon-only-button`](rules/swift-no-icon-only-button.yml) | error | `Button` and `Menu` labels made of a single `Image` with no `accessibilityLabel`. Pass a title with `systemImage:` or use a `Label`, plus `.labelStyle(.iconOnly)` if needed. |
| [`swift-no-index-foreach-identity`](rules/swift-no-index-foreach-identity.yml) | error | `ForEach` and `List` over `indices`, `0..<items.count`, or `id: \.offset`. Identify rows by the element. |
| [`swift-no-navigation-view`](rules/swift-no-navigation-view.yml) | error | The deprecated `NavigationView`. Use `NavigationStack` or `NavigationSplitView`. |
| [`swift-no-observable-object`](rules/swift-no-observable-object.yml) | error | Types that conform to `ObservableObject`. Use the `@Observable` macro so views update only for the properties they read. |
| [`swift-no-on-tap-gesture`](rules/swift-no-on-tap-gesture.yml) | error | `onTapGesture` without a tap count or location. Use a `Button` so VoiceOver, keyboard, and Voice Control users can activate it. |
| [`swift-no-print-changes`](rules/swift-no-print-changes.yml) | error | Leftover `Self._printChanges()` and `Self._logChanges()` debugging calls. |
| [`swift-no-single-parameter-on-change`](rules/swift-no-single-parameter-on-change.yml) | error | The deprecated one-parameter `onChange(of:perform:)`. Use the zero- or two-parameter closure. |
| [`swift-no-unstable-view-id`](rules/swift-no-unstable-view-id.yml) | error | `.id()` given `UUID()`, `Date()`, `.now`, or a random value, which recreates the view on every update. Pass a stable identifier. |

### Python

| Rule | Severity | Reports |
| --- | --- | --- |
| [`python-no-read-bytes-slice`](rules/python-no-read-bytes-slice.yml) | error | Prefix slices such as `path.read_bytes()[:4]`, `path.read_text()[:100]`, or `f.read()[:4]` that read an entire file into memory just to inspect leading bytes or characters. Open the file and call `f.read(n)` instead. Skips suffix slices (`[4:]`) and trailing trims (`[:-1]`). |

### Django

These rules keep query logic on the model, its custom Manager, or its custom QuerySet. Views, tasks, services, forms, admin classes, and management commands call named methods such as `for_user(user)`, `is_live()`, `with_totals()`, `set_processing()`, and `create_invoice(...)` instead of building ORM queries by hand. The rules are deliberately strict: they produce fat managers and querysets, because duplication on one class is visible and fixable, and duplication across many views is not. Split a large manager into several QuerySet classes or a `querysets/` package rather than moving queries back out.

| Rule | Severity | Reports |
| --- | --- | --- |
| [`django-no-query-outside-models`](rules/django-no-query-outside-models.yml) | error | `.filter()`, `.exclude()`, `.annotate()`, `.aggregate()`, `.extra()`, and `.raw()` on any receiver, and `.update()` on a manager or a chain that starts from one. Each chain is reported once, at its outermost query call. Add or reuse a named QuerySet method. |
| [`django-no-get-with-filter`](rules/django-no-get-with-filter.yml) | error | `.get()` on a manager or queryset chain with any lookup other than a lone `pk=` or `id=`, a positional `Q`, or a `**kwargs` splat. Scope first, as in `.for_client(client).get(pk=pk)`. |
| [`django-no-create-outside-managers`](rules/django-no-create-outside-managers.yml) | error | `.create()`, `.bulk_create()`, `.get_or_create()`, and `.update_or_create()` on `objects`, `_default_manager`, or `_base_manager`. Add a `create_<model>()` Manager method. |
| [`django-no-q-outside-models`](rules/django-no-q-outside-models.yml) | error | `Q(...)` and `models.Q(...)`, which otherwise let a hand-built filter reach `.filter(q)` from a helper. Put the condition in a named QuerySet method. |
| [`django-no-select-for-update-outside-models`](rules/django-no-select-for-update-outside-models.yml) | error | `.select_for_update()`. Put the row lock in a transition method on the model or its QuerySet. |

Calls that only shape or read a result stay allowed everywhere: `.all()`, `.none()`, `.count()`, `.exists()`, `.first()`, `.last()`, `.order_by()`, `.select_related()`, `.prefetch_related()`, `.values()`, `.only()`, `.defer()`, and `.get(pk=...)`.

Every rule skips `models.py`, `models/`, `managers.py`, `managers/`, `querysets.py`, `querysets/`, `migrations/` (data migrations use historical models without custom managers), and test modules (`tests.py`, `tests/`, `test_*.py`, `*_tests.py`, `conftest.py`). The query, `get`, and `Q` rules also skip django-filter modules (`filters.py` and `filters/`), because a FilterSet is a declared query module. Creating and locking rows is still reported there.

ast-grep has no type information, so the rules match by method name. Limits:

- `django-no-query-outside-models` reports `.filter()` and the other query methods on any receiver, including non-ORM calls such as pandas `DataFrame.filter()` or `.aggregate()`, matplotlib `Axes.annotate()`, and SQLAlchemy `Query.filter()`. Suppress a deliberate non-ORM call with `# ast-grep-ignore: django-no-query-outside-models` and a comment naming the library, or exclude an analysis package from the `django` hook with `exclude`. The built-in `filter()` function is not reported.
- `.update()`, `.get()`, and the create methods are reported only on a manager (`objects`, `_default_manager`, `_base_manager`), on a chain that contains one, or on `get_queryset()`, so `dict.update()`, `dict.get()`, and HTTP clients are not reported. A queryset held in a variable, as in `qs.update(...)`, or a related manager, as in `user.items.create(...)`, is not reported by those rules. Its `.filter()` or `.exclude()` calls are.
- A nested query in an argument, as in `filter(pk__in=Other.objects.filter(...))`, is a second query and is reported separately.
- Code that works on any model, such as `model.objects.get(**kwargs)` or `apps.get_model(label).objects.filter(...)`, has no single QuerySet to move to. Suppress it with a comment that says why.

Management commands are reported like any other caller. One-off data-repair or import scripts that will never become reusable can be kept out of the hook with `exclude`:

```yaml
repos:
  - repo: https://github.com/joshuadavidthomas/ast-grep-rules
    rev: main
    hooks:
      - id: django
        exclude: '^app/legacy/'
```

### Pi

| Rule | Severity | Reports |
| --- | --- | --- |
| [`pi-extension-no-console-log`](rules/pi-extension-no-console-log.yml) | error | `console.log` in a typed Pi extension entry point. Use `ctx.ui`, tool result rendering, or a message or entry renderer. |

### OpenCode

| Rule | Severity | Reports |
| --- | --- | --- |
| [`opencode-plugin-no-console-log`](rules/opencode-plugin-no-console-log.yml) | error | `console.log` in TypeScript modules that import OpenCode's plugin API. Use TUI feedback, structured server logging, or a tool result. |
| [`opencode-plugin-no-console-log-tsx`](rules/opencode-plugin-no-console-log-tsx.yml) | error | The same OpenCode plugin check for TSX modules. |

### Svelte

| Rule | Severity | Reports |
| --- | --- | --- |
| [`svelte-no-create-event-dispatcher`](rules/svelte-no-create-event-dispatcher.yml) | error | `createEventDispatcher` imports and direct calls. Svelte 5 components should declare and call callback props. |

The wrapper registers [`tree-sitter-svelte`](https://github.com/tree-sitter-grammars/tree-sitter-svelte) as an ast-grep custom language, so Svelte rules can match component and template nodes such as `{#if}` and `{#each}` blocks. It injects every `<script>` body as TypeScript so script rules also work with plain and `lang="ts"` blocks.

The parser installs without a compiler on glibc Linux x64, macOS x64 and arm64, and Windows x64. Linux arm64 and Windows arm64 or 32-bit x86 build the parser from source and need Python plus a native compiler. The pinned ast-grep CLI does not support other targets such as musl Linux.

## Add or change a rule

1. Add the rule under `rules/<prefix>-<rule-id>.yml`.
2. Add valid and invalid examples under `tests/<prefix>-<rule-id>-test.yml`.
3. Run `just test`.
4. If the expected findings changed, run `just test --update-all` and review the snapshots in `tests/__snapshots__/`.
5. Add or update the rule in the reference above.

Use `common-` for files that contain rules for several languages and a language prefix such as `rust-` for files tied to one language. Start every rule ID with its language, such as `rust-no-deny-warnings`. Keep rule IDs stable, descriptive, and kebab-cased.

## Repository layout

- `rules/` contains the rule definitions.
- `utils/` contains utility rules shared across rule files, used through `matches`.
- `tests/` contains valid and invalid examples, generated snapshots, and real `.svelte` and `Cargo.toml` scan tests.
- `sgconfig.yml` defines the rules, tests, custom Svelte and TOML languages, and script injection.
- `bin/ast-grep-rules.mjs` resolves the native parsers, renders the config paths, and runs the pinned ast-grep CLI.
- `.agents/skills/ast-grep/` contains the local agent guide for writing and debugging rules.

## License

ast-grep-rules is licensed under the MIT license. See [`LICENSE`](LICENSE) for details.
