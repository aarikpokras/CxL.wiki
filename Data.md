## Data types

See [data types](https://github.com/aarikpokras/CxL/wiki/io-Module#data-types)

|Type|Description|Equivalent in C++|
|--|--|--|
|`str`|A string of characters|`char` arrays or `std::string`|
|`num`|A number|`double`, `float`, and `int`, all in one.|
|`strarr`|An array of strings|`string` arrays|

## Using data
> [!Important]
> For each of these, `item` will be used as the variable name. You can (and should) replace this with your desired variable name in your program.

### To create a variable of any data type, you can use:

#### Copy Initialization (recommended)
```cpp
type item = value;
```

#### Direct Initialization
```cpp
type item(value);
```

Both of these can be used, and they will retain full functionality.

### `str`
A string of characters.\
String literals and other `str`s can be put into `str` variables.

### `num`
A number.\
Integers, floats, doubles and other `num`s can be put into `num` variables.

### `strarr`
An array of strings.\
`str` objects can be put into `strarr`s.