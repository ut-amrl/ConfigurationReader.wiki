Welcome to the ConfigurationReader wiki!

## Table of Contents
* [Requirements](#requirements)
* [Documentation](#documentation)
  * [Importing Keys](#importing-keys)
  * [Using Keys](#using-keys)

## Requirements
1. Configuration files shall consist of sets of Lua files that allow for the definition of typed configuration parameters
2. The configuration files should allow for parameters to be defined across multiple files and allow for multiple sub trees within a table
    * Importing one config file into another config file is part of that goal
3. The parameters must be typed. The types currently in use within our C++ Constants file are:
    * `int`
    * `unsigned int`
    * `float`
    * `double`
    * `string`
    * `Eigen::Vector2f`
4. Macros shall be defined in C++ that allow for the declaration of new parameters
    * This should have the rough macro signature of: `DeclareConfigValue(key, subtree_name, bounds)`
         * Rough starting point: [C Macros](https://gcc.gnu.org/onlinedocs/cpp/Macros.html)
    * `bounds` are the lower and upper bounds of a parameter and should be optional. We should be able to define parameters with no bounds, with only a lower bound, only an upper bound or with both bounds
5. A Configration Reader class shall be defined in C++
    * This class shall take a vector of file names in its constructor, representing a set of configuration files
    * This class shall load the configuration parameters from the files and store them
6. A configuration file should be able to be passed into the program as a command line parameter
    * There should be a default filename as well
    * This may need to wait to be finalized until the command line reader system has been updated, but the current system does provide the base functionality
7. There should be an error thrown at runtime if a parameter is not present within the configuration files.
8. The parameters should update during runtime when a configuration file has been modified
    * A "dirty" flag should be added to the configuration reader such that a main function can know when it needs to be read again
    * When this flag is set to true, the main function will then update its local copy of the parameters

Example Lua config file:

```Lua
-- Attacker sub-tree
Attacker = {
  aim_width = DegToRad(1.4);
  drive_offset = Vector2(0.1, 0.2);
};

if RobotID == 1 then
  drive_offset = Vector2(0.02, 0.03);
end
```

Lua API starting points:
 * https://eliasdaler.wordpress.com/2014/07/18/using-lua-with-cpp-luabridge/
 * https://github.com/ThePhD/sol2

## Documentation
### Importing keys
In order to use the configuration reader, you'll first need a Lua file with the appropriate variables. For example:
```Lua
testString = "This is a string!"
tree = {
  stree = {
    number = 42;
  };
};
```
Additionally, you'll need to `#include "reader.h"` in your program.
After that, you'll be able to read in variables from the Lua file into your C++ code using the macros for the supported types.

The macros take the format `NEW_TYPE(key, subtree)` and the supported types are as follows:
* Integer - `NEW_INT(key, subtree)`
* Unsigned Integer - `NEW_UINT(key, subtree)`
* Double - `NEW_DOUBLE(key, subtree)`
* Float - `NEW_FLOAT(key, subtree)`
* String - `NEW_STRING(key, subtree)`
* Eigen::Vector2f - _implementation TBD_

_If the variable doesn't have a subtree, you should use the empty string `""` in place of the subtree value_

So for the above file, you could import `testString` by adding `NEW_STRING("testString", "")` to the `init()` function of the `reader.cpp` file. Additionally you should make sure the `NUM_CONFIG_VARS` constant is up to date (_details of where to add the list of keys to import from the Lua file are still TBD, but for now this is where they go_).

If the key has more than one subtree, you should include all of them in the subtree string separated by `.`'s. For example `NEW_INT("number", "tree.stree")`

### Using keys
After being imported, the values are placed into a vector called `flags` which is of type `ConfigInterface`. The `ConfigInterface` type exists as a parent type of the `ConfigVar<T>` type which stores the values, key, subtrees, and bounds of the variables you import.

When you'd like to use a value that you've imported you just have to use the appropriate macro. _Again, exact implementation is TBD_