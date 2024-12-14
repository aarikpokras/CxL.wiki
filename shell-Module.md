## Functions
### `execute`
Execute a command in the shell and get its return value.
```cpp
int execute(const char *command)
```
### `move_file`
Move or rename a file. A non-zero value of this function indicates a failure. It will warn the user before the operation is performed.
```cpp
int move_file(const char* origin, const char* destination)
```
You may be wondering why this is not in the fs module. So do I.