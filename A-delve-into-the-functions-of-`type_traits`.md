One major aspect in the handling of types lies in the `type_traits` library. This library introduces operations otherwise unseen in other libraries. 

Let's see how one such operation from `type_traits` is implemented. 

Take `remove_reference`:
```cpp
template <typename T> struct remove_reference { typedef T type; };
```
This is the base case; in this scenario, the end developer passes a non-reference value, by which `type` would just reflect it back.

Other cases are equally simple, just a matter of template specializing the struct:
```cpp
template <typename T> struct remove_reference<T&> { typedef T type; };
template <typename T> struct remove_reference<T&&> { typedef T type; };
```

Since C++17, a neater way has been introduced with the addition of `_v` and `_t` suffixes. Originally, it was required for one to `remove_reference<T>::type` in order to access the result, but now, by adding a `_v` or `_t` (standing for "*value*" and "*type*" respectively), the value would be directly accessiable.

This is achievable via a simple `using` statement:
```cpp
template <typename T> using remove_reference_t = typename remove_reference<T>::type;
```

One of the functions I find most interesting is `std::is_same`, which is implemented as such
```cpp
template <typename T, typename U> struct is_same {static constexpr bool value = false;};
template <typename T> struct is_same<T, T> {static constexpr bool value = true;};
```
Let's take this step by step. 
- `template <typename T, typename U> struct is_same;` defines a template struct that takes `T` and `U`
- `{static constexpr bool value = false;};` is where the real magic happens. Since the second template specialization takes 2 arguments, both being of the same type (`<T, T>`), this default case would always be false, therefore `value = false;`.

Before this, I had never realized the significance of this type of design, with my mindset of always using functions for everything. 
