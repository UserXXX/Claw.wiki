The action node contains information of one action that shall be performed when the parent [actionblock node](https://github.com/UserXXX/Claw/wiki/Actionblock-Node) is executed.

### Example
    [action device=keyboard usage=0x00000042 page=0x00000007 value=0x00000001]

### Tag
Not allowed.

### Attributes
#### device
Required. The device the action that shall be performed would be normally done on. Valid values are "keyboard", "mouse" and "hotkey". "hotkeys" are sepcial operations, such as volume mute.

#### usage
Required. The command identifier for the action to perform encoded in hex. The function differs by the page attributes value. See the [page and usage value overview](https://github.com/UserXXX/Claw/wiki/Page-and-Usage-value-overview) for details.

#### page
Required. Seems to be the index of the page the usage attributes value shall be looked up. The value is encoded in hex. See the [page and usage value overview](https://github.com/UserXXX/Claw/wiki/Page-and-Usage-value-overview) for details.

#### time
Optional. Is only allowed if the parent [actionblock node](https://github.com/UserXXX/Claw/wiki/Actionblock-Node) specifies macro as tag. This is the time in milliseconds encoded in hex when to perform the action. The default value is zero. The value is interpreted as follows: Perform the actions in the parent [actionblock node](https://github.com/UserXXX/Claw/wiki/Actionblock-Node) from top to bottom (first to last child node). The time value is the offset of this action to the preceding action in ms.

#### value
Optional. This specifies the state the "usage"-device shall be brought to. 0 means released, 1 means pressed for normal keys. The only known exception is the mouse scroll wheel, here means 1 scroll up and 256 scroll down. The value is encoded in hex.

### Child nodes
None allowed.