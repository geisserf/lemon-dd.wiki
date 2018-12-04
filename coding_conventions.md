# Coding conventions

The coding conventions we use correspond to the [Google c++ style guide](https://google.github.io/styleguide/cppguide.html), except for:

* Always put the "const" keyword to the **right** of what is const - i.e., a const int is ```int const x```.
* Use c++11 (or c++14/c++17) features where it is possible. Especially, **use the [standard algorithm library](http://en.cppreference.com/w/cpp/algorithm)** instead of implementing your own versions of common functions.
* Place the asterisk that denotes a pointer and the ampersand for a reference next to the **variable name** and not next to the type, i.e., write ```int &x``` and ```SearchEngine *search```.

Especially, respect the last part of the [reference/pointer rule](https://google.github.io/styleguide/cppguide.html#Pointer_and_Reference_Expressions)
 (which we can't enforce with clang-format):

It is allowed (if unusual) to declare multiple variables in the same declaration, but it is disallowed if any of those have pointer or reference decorations. Such declarations are easily misread.

```
// Fine if helpful for readability.
int x, y;
int x, *y;  // Disallowed - no & or * in multiple declaration
char * c;  // Bad - spaces on both sides of *
const string & str;  // Bad - spaces on both sides of &
```

