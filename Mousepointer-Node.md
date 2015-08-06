The mousepointer node represents a pointing control, conisting of an x- and y-axis.

### Example
    [mousepointer=0x00010030 name=Cursor
    ... child nodes ...]

### Tag
Required. A unique number identifying the control, encoded in hex.

### Attributes
#### name
The name of the control.

### Child nodes
Exactly two [mouseaxis nodes](https://github.com/UserXXX/Claw/wiki/Mouseaxis-Node), the first is named "X Axis" and the second "Y Axis".