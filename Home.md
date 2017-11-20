Welcome to the ConfigurationReader wiki!

**Requirements**
* Configuration files shall consist of sets of Lua files that allow for the definition of typed configuration parameters
* The configuration files should allow for parameters to be defined across multiple files and allow for multiple sub trees within a table
* The parameters must be typed. The types currently in use within our C++ Constants file are:
** int
** unsigned int
** float
** double
** string
** char []
** Eigen::Vector2f
