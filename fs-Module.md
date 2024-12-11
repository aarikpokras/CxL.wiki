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

### `write_file`
Write to a file
```cpp
int write_file(std::string file, std::string content)
```
If anything other than a `0` is returned, the file could not be opened.