# Concepts of functional programming
### for examples refer to [this.](https://medium.com/the-renaissance-developer/concepts-of-functional-programming-in-javascript-6bc84220d2aa)

**Functional Programming**
*  Functional programming is a programming paradigm - a style of building the structure and elements of computer programs - that treats computation as the evaluation of mathematical functions and avoids changing-state and mutable data

**Pure functions**
* returns the same result if given the same arguments (it is also referred as deterministic)
* It does not cause any observable side effects

**Pure function benefits**
* The code’s definitely easier to test
* We don’t need to mock anything
* A simple example would be a function to receive a collection of numbers and expect it to increment each element of this collection.

**Immutability**
* Unchanging over time or unable to be changed.
* When data is immutable, its state cannot change after it’s created
* Instead, you create a new object with the new value.