The mousepointer assignment node is a container node for assigning values to mouse axes.

### Example
    [mousepointer=0x00010030
    ... child nodes ...]

### Tag
Required. Specifies the unique number of the mousepointer control to assign values to. The number must be the same as the number passed in the [mousepointer node](https://github.com/UserXXX/Claw/wiki/Mousepointer-Node) in the controls collection.

### Attributes
None allowed.

### Child nodes
Exactly two [mouseaxis assignment nodes](https://github.com/UserXXX/Claw/wiki/Mouseaxis-Assignment-Node).