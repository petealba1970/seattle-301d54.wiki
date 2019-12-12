   Functional programming is a programming paradigm — a style of building the structure and elements of computer programs — that treats computation as the evaluation of mathematical functions and avoids changing-state and mutable data — Wikipedia.
The first fundamental concept we learn when we want to understand functional programming is pure functions. Here is a very strict definition of purity:  It returns the same result if given the same arguments (it is also referred as deterministic)
It does not cause any observable side effects.
                                 Strategies
Here are some straightforward to implement methods that can lead to easier to read code:
1.Return early from functions:
function showProfile(user) {
  // People often inline such checks
  if (user.authenticated === false) { return; }
  // Stay at the function indentation level, plus less brackets

2.Cache variables so functions can be read like sentences
3. Check for Web APIs before implementing your own functionality
Other ways to refactor code:
Immutability
When data is immutable, its state cannot change after it’s created. If you want to change an immutable object, you can’t. Instead, you create a new object with the new value. We handle mutability in iteration by using recursion.
With recursion, we keep our variables immutable. The list and the accumulator variables are not changed. It keeps the same value.
--
Referential transparency
Basically, if a function consistently yields the same result for the same input, it is referentially transparent.
pure functions + immutable data = referential transparency.
--Functions as first-class entities
The idea of functions as first-class entities is that functions are also treated as values and used as data.
Functions as first-class entities can:
refer to it from constants and variables
pass it as a parameter to other functions
return it as result from other functions
The idea is to treat functions as values and pass functions like data. This way we can combine different functions to create new functions with new behavior.
--Higher-order functions
When we talk about higher-order functions, we mean a function that either:
takes one or more functions as arguments, or
returns a function as its result.

 --The map method transforms a collection by applying a function to all of its elements and building a new collection from the returned values.
