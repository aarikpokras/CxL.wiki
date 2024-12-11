## Reading command-line arguments
Arguments are in the `argv` array and the amount of arguments are in the `argc` int. To select one argument, you can use the subscript operator:
```cpp
prints(argv[1]);
```
To print all of them:
```cpp
for (int i = 0; i < argc; i++) {
  prints(argv[i] + "\n");
}
```
C's `int` must be used here because the `argv` array only has the subscript operator overloaded for `int`.

## Basic I/O program
To read input, use the `read()` function.
```cpp
prints("Name: ");
str name = read();
prints("Hello, " + name + "!");
```