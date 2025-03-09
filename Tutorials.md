## Your first CxL program
Here's a quick crash course:
* Every file must include the `io` library by putting `use@io` at the very beginning of the file.
* Each data type has its own restrictions, described in [io Module functions](https://github.com/aarikpokras/CxL/wiki/io-Module#functions).
* The main program is started with `start` and ended with `end`.
* Functions cannot be defined within the main program (in between `start` and `end`)

### Hello world program
First, start the program off with the `use` directive and the `start` macro.
```cpp
use@io

start
```

In between the `start` and `end` macros, you can print things.

```cpp
  prints("Hello, world!\n");
```

The `prints` function prints strings of characters. The `\n` creates a new line after "Hello, world!"

Finally, end the program:

```cpp
  exitwith 0;
end
```

`exitwith 0` tells the computer that the program ran the way it should.

Save the file as `hello.cxl` and exit.

#### For Linux, macOS, and UNIX systems:

Finally, compile it by using `cxlc`:
```
cxlc hello.cxl
```

#### For Windows:

Finally, compile it by using `cxlc.py`:
```
python3 cxlc.py hello.cxl
```

Then run `./hello`.

Congrats! You just made your first CxL program!

## Loops
Sure, to print "hello" five times, you can write
```cpp
use@io

start
  prints("Hello!\n");
  prints("Hello!\n");
  prints("Hello!\n");
  prints("Hello!\n");
  prints("Hello!\n");
end
```

But this is long and boring. To solve this, you can use loops.

Loops in CxL are a bit different from in different languages. If you've ever used JavaScript, CxL's loop syntax is similar to JavaScript's `setTimeout` function and other similar functions.

Here's a loop to print "Hello" five times. Use the `void` return type because it returns nothing:
```cpp
use@io

void loop_function() begin
  print("Hello!\n");
end

start
  loop(loop_function, 5);
end
```

Notice how the function passed to `loop` has a `void` return type and accepts no arguments.

[C/C++ `for` loops](https://www.w3schools.com/c/c_for_loop.php) are also supported.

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

`use@io` - Import the `io` module\
`str ask_name() begin` - Start a function with the return type `str` called `ask_name`\
`prints("Name: ")` - Print "Name: " to the console as the prompt\
`str name = read()` - Read user input\
`exitwith name` - Return the user's name from the function\
`end` - End the function

`start` - Start the main program\
`str x = ask_name()` - Make a `str` called `x` that calls `ask_name`\
`prints("Hello, " + x + "!\n")` - Greet the user with their name, stored in `x`\
`exitwith 0` - Tell the computer that the program ran successfully\
`end` - End the main program