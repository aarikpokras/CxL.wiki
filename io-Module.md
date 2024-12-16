## Data types

> [!Important]
> All files must include the `io` module and have the `start` and `end` keywords. Here's an example:
> ```cpp
> use@io
> 
> start
>   prints("Welcome to CxL!\n");
>   exitwith 0;
> end
> ```

### `str`
#### Operators
|Operator|Purpose|Usage|
|--|--|--|
|`+`|Concatenate two `str` objects|`str1 + str2` or `str1 + "other string"`|
|`+=`|Add one string onto another|`str1 += str2` or `str1 += " other string"`|
|`==`|Compare two `str` objects|`if (str1 == str2)` or `if (str1 == "some other stuff")`|
|`!=`|Test if two `str` objects aren't the same|`if (str1 != str2)` or `if (str1 != "other string")`|
#### Methods
|Method|Purpose|Usage|
|--|--|--|
|`size()`|Get the length of the `str`|`str1.size()`|

### `num`
#### Operators
|Operator|Purpose|Usage|
|--|--|--|
|`+`|Add two `num` objects|`num1 + num2` or `num1 + 4`|
|`-`|Subtract two `num` objects|`num1 - num2` or `num1 - 8`|
|`*`|Multiply two `num` objects|`num1 * num2` or `num1 * 5`|
|`/`|Divide two `num` objects|`num1 * num2` or `num1 * 9`|
|`+=`|Add the value of one `num` object onto another|`num1 += num2` or `num1 += 4`|
|`-=`|Subtract the value of one `num` object from another|`num1 -= num2` or `num1 -= 3`|
|`*=`|Multiply the value of one `num` object by another|`num1 *= num2` or `num1 *= 2.5`|
|`/=`|Divide the value of one `num` object by another|`num1 /= num2` or `num1 /= 3`|
|`++`|Increment the `num` object by one|`++num1`|
|`--`|Decrement the `num` object by one|`--num1`|
|`>`|Test whether the value of one `num` is greater than another|`if (num1 > num2)`|
|`<`|Test whether the value of one `num` is less than another|`if (num1 < num2)`|
|`>=`|Test whether the value of one `num` is greater than or equal to another|`if (num1 >= num2)`|
|`<=`|Test whether the value of one `num` is less than or equal to another|`if (num1 <= num2)`|
|`==`|Compare two `num` objects|`if (num1 == num2)` or `if (num1 == 2)`|
|`!=`|Test if two `num` objects aren't the same|`if (num1 != num2)` or `if (num1 != 2)`|

#### Methods
No methods exist for `num` objects.

### `strarr`
#### Operators
`strarr` objects have no operators and are not meant to be compared.
#### Methods
|Method|Purpose|Usage|
|--|--|--|
|`join(std::string delim)`|Make the `strarr` into a string so that it can be used by `print()`. `delim` is what goes in between the joined elements of the array.|`arr1.join(" ")`|
|`items()`|Get the amount of items, in `num` form, of the `strarr`.|`arr1.join(" ")`|

## Functions
### `print`
For use with `std::string`s (i.e. joined `strarr`s)
```cpp
void print(std::string s)
```
### `printi`
For use with `num`s.
```cpp
template <typename T>
void printi(num<T> i)
```
### `prints`
For use with `str`s.
```cpp
void prints(str s)
```

### `read`
Reads a line of input and returns a `str`.
```cpp
str read()
```

### `chomp`
Removes the last character of the passed `str` object.
```cpp
str chomp(str what)
```

### `loop`
Performs the passed function `times` times. Function must have a `void` return type and accept no arguments.
```cpp
void loop(void (*what)(void), num<int> times)
```
Here's an example:
```cpp
use@io

void say_hello() begin
  prints("Hello from a loop!\n");
end

start
  loop(say_hello, 4);
end
```