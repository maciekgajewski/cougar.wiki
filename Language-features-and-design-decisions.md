The table lists language features that should or should not go into the language, together with some brief rationale.

| Feature | In? | Why |
| --- | :---: | --- |
|Modules| Yes | From the get go. Code should compile to binary, opaque modules |
|Preprocessor|No| |
|Templates|Yes| Even more aggressive than n C++, but with simpler syntax and mental model|
|Structs|Yes||
|Classes|Yes| Possibly just structs with different default access, like in C++ |
|Unions|*?*|Maybe only tagged union, aka variant?|
|Pointers|Yes|It is supposed to be language similar to C and C++. Pointers are core tool in these|
|References|*MAYBE NOT*|They are nice abstraction and syntax sugar, but create confusion and complication to the type system|
|Const type modifier|*MAYBE NOT*|Consts refs and const methods are nice way of defining API, and providing optimization opportuniites, but they increase complexity of the type system|
|Coroutines|Yes|Stackless. There should be a minimal async I/O lib in the language standard lib|
|Lambdas|Yes|No idea how the syntax and capturing should work.|
|Statements are expressisons|*?*|It is nice, but may create weird syntax. C++ doesn't have it, but I see it often emulated by using anonymous lambdas|


