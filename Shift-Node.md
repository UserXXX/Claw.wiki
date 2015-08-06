The shift node represents one mode of a device form a device group.

### Example
    [shift=cd957a00-26bf-4577-89ff-676166fe3b28 fallback=469e0eec-57b9-4d94-ae08-968aa4cddfcd name='Mode 2'
    ... child nodes ...]

### Tag
Required. A [UUID](https://en.wikipedia.org/wiki/Universally_unique_identifier) identifying this shift.

### Attributes
#### fallback
Not allowed for the first shift node of the parents [shifts node](https://github.com/UserXXX/Claw/wiki/Shifts-Node), required for all following shift nodes. The [UUID](https://en.wikipedia.org/wiki/Universally_unique_identifier) of the shift thats controls are used if the mode is unprogrammed or not available. This defaults to the [UUID](https://en.wikipedia.org/wiki/Universally_unique_identifier) of the first shift in the parent [shifts node](https://github.com/UserXXX/Claw/wiki/Shifts-Node).

#### name
The shifts name.

### Child nodes
In this order:
* One selectionset node (required), this node contains the information neccesary to determine the active mode by the state of the device.
* One [assignments node (optional)](https://github.com/UserXXX/Claw/wiki/Assignments-Node)