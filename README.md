# Learn to Code with Rust: my answers

My solutions to the exercises in Boris Paskhaver's Udemy course *Learn to Code with Rust*. The course materials are from the course repo, [paskhaver/learn-to-code-with-rust](https://github.com/paskhaver/learn-to-code-with-rust). The answers are mine and may differ from the instructor's.

## Layout

Each folder is an independent Cargo project with its own `Cargo.toml`, named after a course section:

`getting-started`, `variables-and-mutability`, `data-types`, `control-flow`, `functions`, `ownership`, `strings`, `slices`, `structs`, `enums`, `option-and-result-enums`, `error-handling`, `vectors`, `hash-maps`, `generics`, `traits`, `lifetimes`, `closures`, `iterators`, `smart-pointers`, `testing`, `random`, `regular-expressions`, `datetimes`, plus the projects `saladworks` and `warehouse`.

## Run a section

```sh
cd ownership
cargo run     # or: cargo test
```

Some sections use `cargo test` instead of `cargo run`. Check the section's `src/` and any exercise comments.

## Requirements

A recent stable Rust toolchain from [rustup](https://rustup.rs/).

`clean_folders.sh` removes build artifacts (`target/`) from every project.
