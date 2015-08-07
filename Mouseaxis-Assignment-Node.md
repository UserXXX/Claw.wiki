The mouseaxis assignment node assigns a value to the mouse axis.

### Example
    [mouseaxis=0x00010030 envelope=sensitivity
      [sensitivity=29]]

### Tag
Required. Specifies the unique number of the mouseaxis control to assign values to. The number must be the same as the number passed in the [mouseaxis node](https://github.com/UserXXX/Claw/wiki/Mouseaxis-Node) in the controls collection.

### Attributes
#### envelope
The name of the child node that contains the value passed. Also specifies the funtion of the node. Known functions are:

| Name        | Description           |
| ----------- | --------------------- |
| sensitivity | The axis sensitivity. |

### Child nodes
Exactly one node named as the value of the envelope attribute. This node carries the value to pass as tag.