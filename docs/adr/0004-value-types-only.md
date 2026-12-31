# Value types only, no classes

Structs are copied when they are assigned, as in Swift, but ryu-lang has no classes. A single kind of user-defined data keeps the language small and makes it a good way to learn how values are laid out in memory. The cost is that a program cannot share one mutable object between two owners by passing it around. The only thing that can be shared and changed is a variable captured by closures.
