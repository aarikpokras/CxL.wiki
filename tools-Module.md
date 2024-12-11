## Functions
### `remins`
Remove instances of a substring.
```cpp
std::string remins(std::string subject, std::string what, int times)
```
This can be interacted with normally as a `str` object.

### `split`
```cpp
std::vector<std::string> split(std::string subject, std::string delim, int times)
```
This can be put into a `strarr` object as follows:
```cpp
strarr result({split("hello,world", ",", 1)});
```