Because it’s a strongly statically typed compiled purely functional programming language.

* **Compiled:** I won’t have to bother users with a language runtime or virtual machine. (On the other hand, I will have to compile binaries. On the third hand, there is always `runhaskell`.)
* **Functional:** (That’s not to say other languages are dysfunctional.) Functional programming is a paradigm emphasizing functions rather than data structures or objects. It provides for surprisingly dense and expressive code.
* **Pure:** Haskell enforces that each function’s result can only depend on its arguments. Dependencies on persistent state and outside world are minimized and well encapsulated.
* **Static typing:** The compiler knows the type of every function and value and uses this knowledge to find bugs. Indeed, the legend goes that in Haskell, if it compiles, it will most probably work right.
* **Strong typing:** The compiler does not allow implicit type conversions.

All this combined, I expect to achieve a shorter and less buggy program.