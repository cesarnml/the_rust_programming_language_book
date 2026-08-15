# The Rust Programming Language — Reading Checklist

A personal progress tracker as I work through [*The Rust Programming Language*](https://rust-book.cs.brown.edu/foreword.html) (Brown University's interactive edition). Each chapter and section below is a checkbox I tick off as I complete it, with notes captured per chapter at the bottom.

## Table of Contents

- [x] ~~[Foreword](https://rust-book.cs.brown.edu/foreword.html)~~ (done 2026-08-15)
- [x] ~~[Introduction](https://rust-book.cs.brown.edu/ch00-00-introduction.html)~~ (done 2026-08-15)

- [x] ~~[Chapter 1: Getting Started](https://rust-book.cs.brown.edu/ch01-00-getting-started.html)~~ (done 2026-08-15)
  - [x] ~~Installation~~ (done 2026-08-15)
  - [x] ~~Hello, World!~~ (done 2026-08-15)
  - [x] ~~Hello, Cargo!~~ (done 2026-08-15)

- [x] ~~[Chapter 2: Programming a Guessing Game](https://rust-book.cs.brown.edu/ch02-00-guessing-game-tutorial.html)~~ (done 2026-08-15)

- [x] ~~[Chapter 3: Common Programming Concepts](https://rust-book.cs.brown.edu/ch03-00-common-programming-concepts.html)~~ (done 2026-08-15)
  - [x] ~~Variables and Mutability~~ (done 2026-08-15)
  - [x] ~~Data Types~~ (done 2026-08-15)
  - [x] ~~Functions~~ (done 2026-08-15)
  - [x] ~~Comments~~ (done 2026-08-15)
  - [x] ~~Control Flow~~ (done 2026-08-15)

- [ ] [Chapter 4: Understanding Ownership](https://rust-book.cs.brown.edu/ch04-00-understanding-ownership.html)
  - [ ] What is Ownership?
  - [ ] References and Borrowing
  - [ ] The Slice Type

- [ ] [Chapter 5: Using Structs to Structure Related Data](https://rust-book.cs.brown.edu/ch05-00-structs.html)
  - [ ] Defining and Instantiating Structs
  - [ ] An Example Program Using Structs
  - [ ] Methods

- [ ] [Chapter 6: Enums and Pattern Matching](https://rust-book.cs.brown.edu/ch06-00-enums.html)
  - [ ] Defining an Enum
  - [ ] The `match` Control Flow Construct
  - [ ] Concise Control Flow with `if let` and `let...else`

- [ ] [Chapter 7: Packages, Crates, and Modules](https://rust-book.cs.brown.edu/ch07-00-managing-growing-projects-with-packages-crates-and-modules.html)
  - [ ] Packages and Crates
  - [ ] Control Scope and Privacy with Modules
  - [ ] Paths for Referring to an Item in the Module Tree
  - [ ] Bringing Paths Into Scope with the `use` Keyword
  - [ ] Separating Modules into Different Files

- [ ] [Chapter 8: Common Collections](https://rust-book.cs.brown.edu/ch08-00-common-collections.html)
  - [ ] Storing Lists of Values with Vectors
  - [ ] Storing UTF-8 Encoded Text with Strings
  - [ ] Storing Keys with Associated Values in Hash Maps

- [ ] [Chapter 9: Error Handling](https://rust-book.cs.brown.edu/ch09-00-error-handling.html)
  - [ ] Unrecoverable Errors with `panic!`
  - [ ] Recoverable Errors with `Result`
  - [ ] To `panic!` or Not to `panic!`

- [ ] [Chapter 10: Generic Types, Traits, and Lifetimes](https://rust-book.cs.brown.edu/ch10-00-generics.html)
  - [ ] Generic Data Types
  - [ ] Defining Shared Behavior with Traits
  - [ ] Validating References with Lifetimes

- [ ] [Chapter 11: Writing Automated Tests](https://rust-book.cs.brown.edu/ch11-00-testing.html)
  - [ ] How to Write Tests
  - [ ] Controlling How Tests Are Run
  - [ ] Test Organization

- [ ] [Chapter 12: An I/O Project: Building a Command Line Program](https://rust-book.cs.brown.edu/ch12-00-an-io-project.html)
  - [ ] Accepting Command Line Arguments
  - [ ] Reading a File
  - [ ] Refactoring to Improve Modularity and Error Handling
  - [ ] Adding Functionality with Test Driven Development
  - [ ] Working with Environment Variables
  - [ ] Redirecting Errors to Standard Error

- [ ] [Chapter 13: Functional Language Features: Iterators and Closures](https://rust-book.cs.brown.edu/ch13-00-functional-features.html)
  - [ ] Closures
  - [ ] Processing a Series of Items with Iterators
  - [ ] Improving Our I/O Project
  - [ ] Performance in Loops vs. Iterators

- [ ] [Chapter 14: More about Cargo and Crates.io](https://rust-book.cs.brown.edu/ch14-00-more-about-cargo.html)
  - [ ] Customizing Builds with Release Profiles
  - [ ] Publishing a Crate to Crates.io
  - [ ] Cargo Workspaces
  - [ ] Installing Binaries with `cargo install`
  - [ ] Extending Cargo with Custom Commands

- [ ] [Chapter 15: Smart Pointers](https://rust-book.cs.brown.edu/ch15-00-smart-pointers.html)
  - [ ] Using `Box<T>` to Point to Data on the Heap
  - [ ] Treating Smart Pointers Like Regular References
  - [ ] Running Code on Cleanup with the `Drop` Trait
  - [ ] `Rc<T>`, the Reference Counted Smart Pointer
  - [ ] `RefCell<T>` and the Interior Mutability Pattern
  - [ ] Reference Cycles Can Leak Memory

- [ ] [Chapter 16: Fearless Concurrency](https://rust-book.cs.brown.edu/ch16-00-concurrency.html)
  - [ ] Using Threads to Run Code Simultaneously
  - [ ] Transfer Data Between Threads with Message Passing
  - [ ] Shared-State Concurrency
  - [ ] Extensible Concurrency with `Send` and `Sync`

- [ ] [Chapter 17: Fundamentals of Asynchronous Programming: Async, Await, Futures, and Streams](https://rust-book.cs.brown.edu/ch17-00-async-await.html)
  - [ ] Futures and the Async Syntax
  - [ ] Applying Concurrency with Async
  - [ ] Working With Any Number of Futures
  - [ ] Streams: Futures in Sequence
  - [ ] A Closer Look at the Traits for Async
  - [ ] Futures, Tasks, and Threads

- [ ] [Chapter 18: Object Oriented Programming Features](https://rust-book.cs.brown.edu/ch18-00-oop.html)
  - [ ] Characteristics of Object-Oriented Languages
  - [ ] Using Trait Objects to Abstract over Shared Behavior
  - [ ] Implementing an Object-Oriented Design Pattern

- [ ] [Chapter 19: Patterns and Matching](https://rust-book.cs.brown.edu/ch19-00-patterns.html)
  - [ ] All the Places Patterns Can Be Used
  - [ ] Refutability: Whether a Pattern Might Fail to Match
  - [ ] Pattern Syntax

- [ ] [Chapter 20: Advanced Features](https://rust-book.cs.brown.edu/ch20-00-advanced-features.html)
  - [ ] Unsafe Rust
  - [ ] Advanced Traits
  - [ ] Advanced Types
  - [ ] Advanced Functions and Closures
  - [ ] Macros

- [ ] [Chapter 21: Final Project: Building a Multithreaded Web Server](https://rust-book.cs.brown.edu/ch21-00-final-project-a-web-server.html)
  - [ ] Building a Single-Threaded Web Server
  - [ ] From Single-Threaded to Multithreaded Server
  - [ ] Graceful Shutdown and Cleanup

- [ ] [Appendix](https://rust-book.cs.brown.edu/appendix-00.html)
  - [ ] A - Keywords
  - [ ] B - Operators and Symbols
  - [ ] C - Derivable Traits
  - [ ] D - Useful Development Tools
  - [ ] E - Editions
  - [ ] F - Translations of the Book
  - [ ] G - How Rust is Made and "Nightly Rust"

## Chapter Notes

### Chapter 01

### Chapter 02

- ::new - new is an _associated function_ on a type ... you know this because of the double colon preceeding new() (think class method)
- .expect("message") released the Ok value for Result type if no Err was returned ... pretty neat ... but if error was return then program will crash with message
- Cargo.toml dependency versions allow for patch upgrades but will not by default allow for minor upgrades ^0.8.5 = "0.8.5" --> pinned to minor
- shadowing is often uses when you want to convert value from one type to another type (String --> number)

### Chapter 03 

### Chapter 04

### Chapter 05
