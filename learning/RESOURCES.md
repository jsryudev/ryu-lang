# Language Implementation Resources

Stages refer to [PLAN.md](../PLAN.md).

## Knowledge

- [Book: _Crafting Interpreters_ by Robert Nystrom](https://craftinginterpreters.com/)
  The main text, free to read online. It builds a tree-walking interpreter in Java and a bytecode VM in C, so working in Swift means translating the ideas instead of copying the code. Use for: stages 1, 2, and 4.
- [Article: "Simple but Powerful Pratt Parsing" by Alex Kladov](https://matklad.github.io/2020/04/13/simple-but-powerful-pratt-parsing.html)
  A short, focused explanation of operator precedence, with code in Rust. Use for: expression parsing in stage 1.
- [Book: _Types and Programming Languages_ by Benjamin C. Pierce](https://www.cis.upenn.edu/~bcpierce/tapl/)
  The standard text on type systems. Use for: going deeper in stage 3.
- [Book: _Computer Systems: A Programmer's Perspective_ by Bryant and O'Hallaron](https://csapp.cs.cmu.edu/)
  How programs run on real hardware. Use for: selected chapters on machine code, memory, and linking in stages 4 and 5.
- [LLVM Tutorial](https://llvm.org/docs/tutorial/)
  Includes Kaleidoscope, a small language built on LLVM. Use for: stage 5.
- [LLVM Language Reference Manual](https://llvm.org/docs/LangRef.html)
  The definition of LLVM IR. Use for: looking up instructions in stage 5.
- [Course: Cornell CS 6120, Advanced Compilers](https://www.cs.cornell.edu/courses/cs6120/2020fa/self-guided/)
  A self-guided online course. Use for: SSA form and optimisation in stage 5.

## Language references

- [The Swift Programming Language](https://docs.swift.org/swift-book/documentation/the-swift-programming-language/)
- [The Rust Programming Language](https://doc.rust-lang.org/book/)
- [The Go Programming Language Specification](https://go.dev/ref/spec)

## Wisdom (Communities)

- [Programming Language Design and Implementation Stack Exchange](https://langdev.stackexchange.com/)
  Questions and answers on language design. Use for: how other languages settled a design question.
