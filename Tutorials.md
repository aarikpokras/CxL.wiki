## Reading command-line arguments
Arguments are in the `argv` array and the amount of arguments are in the `argc` int. To select one argument, you can use the subscript operator:
```cpp
prints(argv[1]);
```
To print all of them, you can use the `argit` macro:
```cpp
argit begin
  prints(argv[i]);
  print("\n");
end
```
C's `int` must be used here because the `argv` array only has the subscript operator overloaded for `int`.

## Basic I/O program
To read input, use the `read()` function.
```cpp
prints("Name: ");
str name = read();
prints("Hello, " + name + "!");
```

## Making functions
Making a function requires a return type and a list of parameters. Here's a basic file with a function that asks for a name and then returns it:
```cpp
use@io

str ask_name() begin
  prints("Name: ");
  str name = read();
  exitwith name;
end

start
  str x = ask_name();
  prints("Hello, " + x + "!\n");
  exitwith 0;
end
```