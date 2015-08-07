The button assignment node contains the information which command is associated with a certain button.

### Example
    [button=0x00090003 role=bands
    ... child nodes ...]

### Tag
Required. Specifies the unique number of the button control to associate with a command. The number must be the same as the number passed in the [button node](https://github.com/UserXXX/Claw/wiki/Button-Node) in the controls collection.

### Attributes
#### role
Required. The role of the assignment. Possible values are:

| role         | Description                                                                     |
| ------------ | ------------------------------------------------------------------------------- |
| bands        | If pressed, the data from the bands list child node has to be used.             |
| unprogrammed | If pressed, nothing happens, but programmed data is associated with the button. |

#### name
Optional. Specifies the name of the button control. This is the same as the one in the [button node](https://github.com/UserXXX/Claw/wiki/Button-Node), not sure what it is used for.

### Child nodes
Exactly one [bands node](https://github.com/UserXXX/Claw/wiki/Bands-Node).