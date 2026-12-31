# ryu-lang

A programming language I am designing, and building with AI, to learn how programming languages work, from source text to native code.

> **Status:** stage 0, designing the language. There is nothing to run yet.

## Roadmap

| Stage | Goal | Status |
| --- | --- | --- |
| 0 | Language sketch and example programs | In progress |
| 1 | Lexer and parser | Planned |
| 2 | Tree-walking interpreter | Planned |
| 3 | Type checker | Planned |
| 4 | Bytecode VM | Planned |
| 5 | Native compilation with LLVM | Planned |
| 6 | One distinctive feature, explored in depth | Planned |
| Later | User-defined generics | Planned, not in the first version |

[PLAN.md](PLAN.md) describes what each stage builds, what it teaches, and when it counts as done.

## Planned architecture

One front end, three ways to run a program. All three must produce the same output for the same example programs.

```mermaid
flowchart LR
    source[Source code] --> lexer[Lexer]
    lexer --> parser[Parser]
    parser --> checker[Type checker]
    checker --> interpreter[Tree-walking interpreter]
    checker --> vm[Bytecode VM]
    checker --> llvm[LLVM IR]
    llvm --> native[Native executable]
```

## Influences

The compiler is written in Swift, the language I know best. Swift, Rust, and Go are the three languages that interest me most, and stage 6 will explore an idea from one of them: Swift's reference counting, Rust's ownership, or Go's concurrency.

## Finding your way around

- [PLAN.md](PLAN.md): the stages in detail
- [docs/language-sketch.md](docs/language-sketch.md): the syntax decided so far
- [docs/adr](docs/adr): design decisions and the reasons behind them
- [learning](learning): what I want to learn, and the books and courses I use
- [Milestones](https://github.com/jsryudev/ryu-lang/milestones): current progress

## How I work

AI writes the code, the tests, and the documentation. I make the design decisions, and I learn through a quiz on each part:

1. The AI explains the concept behind the next part.
2. I answer a quiz about it.
3. The AI implements that part only after I get the quiz right.

## License

[MIT](LICENSE)
