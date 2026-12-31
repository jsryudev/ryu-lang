# Blocks and `if` are expressions

A block has the value of its last expression, and `if` has the value of the branch that runs, as in Rust. The alternative was to treat them as statements and require `return`. Expressions make more work for the compiler, and that work is worth learning: the type checker has to make the branches agree on a type, and the LLVM backend has to merge a value from two paths.
