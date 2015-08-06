The slider node represents a control that is used to switch between multiple states. Buttons with multiple modes (such as the Mad Catz R.A.T.9 mode button) are sliders.

### Example
    [slider=0x00090009 name=Mode
    ... child nodes ...]

### Tag
Required. A unique number identifying the control, encoded in hex.

### Attributes
#### name
The name of the control.

### Child nodes
Any number of [button nodes](https://github.com/UserXXX/Claw/wiki/Button-Node).