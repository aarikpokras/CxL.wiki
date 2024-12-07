## Data types

|Type|Description|Equivalent in C++|
|--|--|--|
|`str`|A string of characters|`char` arrays or `std::string`|
|`num`|A number|`double`, `float`, and `int`, all in one.|
|`strarr`|An array of strings|`string` arrays|

## Using data
> [!Important]
> For each of these, `item` will be used as the variable name. You can (and should) replace this with your desired variable name in your program.
### `str`
To create a `str`, the following options can be used:
#### Copy Initialization (recommended)
```cpp
str item = "yourvalue";
```

#### Direct Initialization
```cpp
str item("yourvalue");
```

Both of these can be used, and they will retain full functionality.