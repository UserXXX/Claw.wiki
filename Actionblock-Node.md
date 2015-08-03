The actionblock node is a container node for actions (single key presses).

### Example
    [actionblock type=repeat
    ... child nodes ...]

### Tag
Optional. The only valid value, if specified is "macro":

    [actionblock=macro
    ...]

If this is specified, a single interaction with the device control will cause the driver to execute the actions programmed. If this is not specified, the actions are executed until the control is released. In other words: If you release the control while the programmed sequence gets executed, it will be interrupted.

### Attributes
#### type
Optional. Valid values are "repeat" and "release". What is given here is determined by the structure of the parent [actioncommand node](https://github.com/UserXXX/Claw/wiki/Actioncommand-Node), see the child nodes section for details.

### Child nodes
* Any number of [action nodes](https://github.com/UserXXX/Claw/wiki/Action-Node)