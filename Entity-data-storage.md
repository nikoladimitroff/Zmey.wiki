# Data formats

Entity data in Zmey is stored in two major categories - per entity class and per world (section). Below are listed how these would look like in both JSON (which will be used during development) and in binary.

## Entity classes

### JSON

```json
{
    "name": "Magician", // The name of the type
    "extends": "Actor", // What type does this one extend (inherit from)
    "components: [{ // A list of components to be added to each instance of the class and their default values
        "name": "transform", // Name of a component
         // Default values of some component specific data
         // Note that this component may already exist in the parents, but this will override the default value
        "position": [1,2,3]
    }, {
        "name": "debugname",
        "debugname": "Pikachu"
    }, {
        ...
    }]
}
```

### Binary blob

```
version
namehash
parenthash
list of component names, flattened, with offsets to the data
component data, flattened
```

* Flattened above refers to the fact that all components of all parents will be listed in the file instead of only the components specific to this class. This is performance improvement during loading as the loader doesn't have to resolve ambiguities between parent classes.
* Offsets to the data refers to offsets from the start of the file to the start of the data section for the particular component

Example binary blob:

```
1.0
1234567890
0987654321
transform 0x20 debugname 0x24 // Example values; 1 is 0x20 bytes from the start of the file; debugname is 0x24 from the start
1 2 3 "testname"
```
