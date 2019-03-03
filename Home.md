Welcome to the ConfigurationReader wiki!

## Table of Contents
* [Usage](#usage)
  * [Importing Parameters](#importing-parameters)
  * [Using Parameters](#using-parameters)
* [Implementation Overview](#implementation-overview)
* [Implementation Specifics](#implementation-specifics)
  * [Reader](#reader)
  * [Configuration Interface](#configuration-interface)
  * [Configuration Types](#configuration-types)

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
Additionally, you'll need to `#include "reader.h"` in your program.
After that, you'll be able to read in variables from the Lua file into your C++ code using the macros for the supported types.

The macros take the format `CFG_TYPE(name, key)` where `name` is plaintext that is the name you will use to refer to the variable elsewhere in your program and `key` is the location of your parameter in the Lua file. The supported types are as follows:
* Integer - `CFG_INT(name, key)`
* Unsigned Integer - `CFG_UINT(name, key)`
* Double - `CFG_DOUBLE(name, key)`
* Float - `CFG_FLOAT(name, key)`
* String - `CFG_STRING(name, key)`
* Eigen::Vector2f - `CFG_VECTOR2F(name, key)`

So for the above file, you could import `testString` by adding `CFG_STRING(someString, "testString")` to the top (or bottom) of the `reader.cpp` file (inside the `configuration_reader` namespace).

Additionally you'll need to include a forward declaration for `someString` in the `reader.h` file as follows: `extern const string& someString;`

If the key has more than one subtree, you should include all of them in the `key` string separated by `.`'s. For example `CFG_INT(someNum, "tree.stree.number")`

### Using parameters
To retrieve the value of a specific parameter simply use the global variable that has been created for you. The variable will have the name you specified in the macro `CFG_TYPE(name, key)` with the characters `CONFIG_` appended to it. Below you can see a small code snippet that puts it all together. Additional detail can be found in the example [main.cpp](https://github.com/umass-amrl/ConfigurationReader/blob/master/main.cpp) file.

```C++
// In reader.h
extern const string& someString;

// In reader.cc
CFG_STRING(someString, "testString");

// In your main.cc
#include reader.h
int main(){
  std::vector<string> files;
  files.push_back("myfile.lua");
  configuration_reader::CreateDaemon(files); // Spawns a new thread to read in the values in the background
  // You can do something else here and the thread will continue to watch and update the value of CONFIG_someString
  std::cout << configuration_reader::CONFIG_someString << std::endl; // Will print the value of testString from the lua file
  return 0;
}
```

## Implementation Overview

The Configuration Reader program consists of a variety of parts, each of which will have their own section. Here we'll list them and provide a brief description.

* `config_interface` - Each file specified in the [config_types](https://github.com/umass-amrl/ConfigurationReader/tree/master/config_types) folder is a class that stores the variable of the specified type. All of them inherit from the `config_interface` class which ensures that each child type contains functions to retrieve it's key and type.
* `lua_script` - The `lua_script.cc` and `lua_script.h` files contain a binding between the Lua intrepreter and C++.
* `reader` - The `reader.cc` and `reader.h` files contain the implementation of the configuration reader functions.
* `main` - This file contains an example usage of the configuration reader
* `config.lua` - The `config.lua` and `config2.lua` files are example files used for testing the program with the example `main.cc` file.

## Implementation Specifics

### Reader
The `reader.h` and `reader.cc` files contain the main logic of the configuration reader program. A short description of each function is listed below:

`reader.h`
* `const std::string kDefaultFileName` - A constant that stores the default file to be read in if none is provided. Example behavior that utilizes this constant can be see in the `main.cc` file.
* `CFG_TYPE(name, key)` - All of the macros of the form `CFG_TYPE(name, key)` are used to initialize a configuration variable. The `name` argument is for the name that you wish to use to access the variable within the program. It is expanded into a variable name of the type `CONFIG_name`. The `key` is the full path to the variable within the lua file. For usage details, see the [importing parameters](#importing-parameters) section.

`reader.cc`
* `const type& InitType(std::string key)` - All the functions of the generic signature `InitType` take in a `key` as a string (from the macros defined in `reader.h`) and create an entry in the global `unordered_map` that corresponds to the key, with a pointer to a new `ConfigInterface` object as the value. The function then reads in the value from the Lua file and returns a const reference to the private `value` data within the child class of the `ConfigInterface`.
* `void LuaRead(std::vector<std::string> files)` - The `LuaRead()` function takes in a list of file names as a vector of strings and imports them into a new Lua state using the `LuaScript` constructor. It then loops through the keys in the `unordered_map` and uses the `GetType()` function to dynamically determine the correct type of each value. Depending on the type, the function will cast the `ConfigInterface` pointer returned from the `unordered_map` and call the correct `SetVal()` function (which loads in the proper value from the Lua state).
* `void HelpText()` - A simple function that returns text on how to use the program from the command line. See an example that uses the function in the `main.cc` file.
* `void InitDaemon(std::vector<std::string> files)` - The `InitDaemon()` function contains all the logic for a background thread that calls the `LuaRead()` every time any of the files passed in as arguments have are modified with an `IN_MODIFY` event from the inotify API. The function loops indefinitely until the program is ended.
* `void CreateDaemon(std::vector<std::string> files)` - The `CreateDaemon()` function spawns and detaches a new daemon thread that executes the `InitDaemon()` function in the background.

### Configuration Interface
The configuration_interface class is a parent type for all the other configuration types. It contains the following functions & data:

* `enum ConfigType` - The `ConfigType` enum is used as a "runtime" typecheck in the `LuaRead()` function (which is in the file `reader.cc`). It allows for the pointers to `ConfigInterface` objecs to be properly cast to their appropiate types at runtime.
* `virtual ConfigType GetType()` - The `GetType()` function returns the type of the object. The `ConfigInterface` returns a null type. All the classes that inherit from the `ConfigInterface` provide their own implementation of this function that returns their specified type.
* `std::string GetKey()` - The `GetKey()` function returns a string that corresponds to the `key` used to hash the value in the `unordered_map` used by the `reader.cc` file. The key is also the full path to the variable in the Lua tables (because it should be a unique identifier for each variable).

### Configuration Types
The configuration types can all be found in the folder [config_types](https://github.com/umass-amrl/ConfigurationReader/tree/master/config_types) and each class is a wrapper for a specific type that we wish to read in from our Lua file. Every class also inherits from the [`ConfigInterface`](#configuration-interface) type. Each configuration type has the following functions:

* `ConfigType(std::string key_name)` - A constructor for the type. Takes in a string for the key as a parameter. Sets the protected `std::string key_` variable to `key_name`.
* `ConfigType(std::string key_name, type upper_bound, type lower_bound)` - An overridden constructor for the type. This constructor only exists for numeric types. An upper and lower bound can be supplied and the respective protected data will be initialized.
* `Type& GetVal()` - The `GetType()` function returns a reference to the `Type val_` protected data of the class.
* `bool SetVal(LuaScript* script)` - This function calls the appropriate Lua binding functions and sets the value of the `Type val_` protected variable from the provided Lua state. The function will return false if the value was unable to be read for any reason. If bounds exist, this function will also check that the value retrieved from the Lua state is within those bounds and return false if it is not acceptable.