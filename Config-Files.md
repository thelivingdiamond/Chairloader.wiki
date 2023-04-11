# Config Files
This is about how to setup and handle mod configuration files. This includes details for users and devs, so make sure to jump to the section you're looking for. 

## Value Types
Config values in chairloader are typed. This helps with both providing the correct editing environment for users and more advanced configuration features internally. The types available are:
- bool
- int
- unsigned int
- enum
- int64
- unsigned int64
- float
- string
- xmlnode

### Boolean (Bool)
This is a very simple type that can be true or false.=

### int
This is a 32 bit signed integer

### unsigned int
This is a 32 bit unsigned integer

### enum
This is an enumerated value, meaning that it can only be one of several specified values. 

### int64
This is a 64 bit signed integer

### unsigned int64
This is a 64 bit unsigned integer 

### float
This is a floating point decimal number.

### string
This is a string of characters, i.e. words and text. 

### xmlnode
This type indicates that it is a parent node for other config values. These can serve as either folders for other config values or as a way to store a custom format of data in the config file.  