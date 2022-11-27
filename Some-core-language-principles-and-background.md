### On the type system

Rust claims to not support overloading, but through traits it does exactly that.
Rust claims to not support implementation through inheritance, but object traits with default function implementations do exactly that.
Object traits take the place of implementing interfaces in other languages, taking the action closer to where it is used.
But this confuses matters, because we have the word trait being used for two different concepts.
There is the trait that describes functionally the constraints on a generic type or function.
But we also have a trait that describes an API exposed by an object.

***

Then we have the Java and C# world, where everything is a class or interface.
Generics are described in terms of the class or interface constraints on the types.
It's so polarised.

***

In Python there is inheritance for functionality, but also there is the idea of "If it quacks like a duck, and walks like a duck, it's a duck". So called Duck Typing.

***

I want strong typing, but with the flexibility offered by Python. Rust and Haskell come closest to this by describing a generic constraint in terms of the functions that can fulfil it, the trait in Rust or class in Haskell, but Rust then muddies the waters by overusing the keyword trait. Maybe we can have that happy medium. Let's have the traits (class in Haskell) of Rust and the interfaces of Java/C#, to keep these ideas separate. Add in the excessively aggressive type inference of Haskell and we're getting closer to my ideal.


