The actionblock node is a container node for actions (single key presses).

### Example
    [actionblock type=repeat
    ... child nodes ...]

### Tag
Optional. The only valid value, if specified is "macro":

    [actionblock=macro
    ...]

If this is not specified, all key strikes will be performed simultaneously. If this is specified, the child nodes of this nodde may specify more information of order and duration the keys are held pressed.

### Attributes
#### type
Optional. Valid values are "repeat" and "release". What is given here is determined by the structure of the parent [actioncommand node](https://github.com/UserXXX/Claw/wiki/Actioncommand-Node), see the child nodes section for details.

### Child nodes
* Any number of [action nodes](https://github.com/UserXXX/Claw/wiki/Action-Node)