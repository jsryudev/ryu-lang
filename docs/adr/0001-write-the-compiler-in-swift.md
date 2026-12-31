# Write the compiler in Swift

The compiler is written in Swift, the language I already know, so that the only new thing to learn is how compilers work. Swift also suits the job: indirect enums and pattern matching are a natural way to represent and walk a syntax tree.

## Considered options

- **Rust** is well suited to compilers, but learning ownership and compiler construction at the same time would make it hard to tell which one is causing a problem. Rust comes in at stage 5, for a small runtime library.
- **Go** has no sum types, which makes syntax trees more awkward to model. It serves as a reference for concurrency design in stage 6.
