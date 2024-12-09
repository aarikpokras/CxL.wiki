## Functions
### `read_file`
Read a file into a `std::vector`
```cpp
std::vector<std::string> read_file(std::string file)
```
This can be put into a `strarr` using the following:
```cpp
strarr name({read_file("./file.txt")});
```