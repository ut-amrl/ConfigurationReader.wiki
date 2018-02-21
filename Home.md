Welcome to the ConfigurationReader wiki!

## Table of Contents
* [Usage](#usage)
  * [Importing Parameters](#importing-parameters)
  * [Using Parameters](#using-parameters)
* [Implementation Details](#implementation-details)

## Usage
### Importing parameters
In order to use the configuration reader, you'll first need a Lua file with the appropriate variables. For example:
```Lua
testString = "This is a string!"
tree = {
  stree = {
    number = 42;
  };
};
```
Additionally, you'll need to `#include "reader.cpp"` in your program.
After that, you'll be able to read in variables from the Lua file into your C++ code using the macros for the supported types.

The macros take the format `CFG_TYPE(name, key)` where `name` is plaintext that is the name you will use to refer to the variable elsewhere in your program and `key` is the location of your parameter in the Lua file. The supported types are as follows:
* Integer - `CFG_INT(name, key)`
* Unsigned Integer - `CFG_UINT(name, key)`
* Double - `CFG_DOUBLE(name, key)`
* Float - `CFG_FLOAT(name, key)`
* String - `CFG_STRING(name, key)`
* Eigen::Vector2f - `CFG_VECTOR2F(name, key)`

So for the above file, you could import `testString` by adding `CFG_STRING(someString, "testString")` to the top of the `reader.cpp` file.

If the key has more than one subtree, you should include all of them in the `key` string separated by `.`'s. For example `CFG_INT(someNum, "tree.stree.number")`

### Using parameters
To retrieve the value of a specific parameter simply use the global variable that has been created for you. The variable will have the name you specified in the macro `CFG_TYPE(name, key)` with the characters `CONFIG_` appended to it. For example:

```C++
// Initialize a parameter outside the main method at the top of the file
CFG_STRING(someString, "testString");
int main(){ // Some main method here
  read(); // Reads in the proper value
  cout << CONFIG_someString << endl; // Will print the value of testString from the lua file
  return 0;
}
```

## Implementation Details

Section WIP

After being imported, the values are placed into an `unordered_map` called `config` which is of type `ConfigInterface`. The `ConfigInterface` type exists as a parent type of the various ConfigTypes which store the values, keys, and bounds of the variables you import. Every ConfigType has a `getValue()` function which will return a `const `reference to the value stored within it.