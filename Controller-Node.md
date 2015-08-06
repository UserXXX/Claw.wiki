The controller node represents a group of devices with similar controls (buttons, scroll wheels etc.). The programming for these devices is per controller node, so each device group has the same programmed controls. It is not possible to program each device in an independent way.

### Example
    [controller=c9e4beb7-9967-4ce8-8fbc-02ca04f453d8 group=Mice
    ... child nodes ...]

### Tag
Required. A [UUID](https://en.wikipedia.org/wiki/Universally_unique_identifier) used to identify this controller node. The identifier is constant for a specific group of controls. Known values are:

| Identifier                           | Devices |
| ------------------------------------ | ------- |
| c9e4beb7-9967-4ce8-8fbc-02ca04f453d8 | R.A.T. mice: <ul><li>Call Of Duty: Black Ops - Stealth Mouse</li><li>Cyborg R.A.T. 5</li><li>Cyborg R.A.T. 7</li><li>Contagion</li><li>Albino</li><li>Cyborg R.A.T. 5</li><li>Cyborg R.A.T. 7</li><li>Cyborg R.A.T. 9</li><li>Mad Catz R.A.T. 5</li><li>Mad Catz R.A.T. 7</li><li>Mad Catz R.A.T. 9</li></ul> |
| 7dd18c88-ccc8-4fe7-ae24-17fcb414aa53 | Strike 7 keyboards: <ul><li>Cyborg Strike 7</li><li>Mad Catz Strike 7</li></ul> |
| 4ae960ae-0df5-4cf5-8d9a-f90a660afa73 | Mad Catz Strike 5 |
| 6ad0bb35-7395-435c-a710-63ffb566aa0c | R.A.T.M |
| e3d5b5a4-8391-430d-b538-0041c6934bb5 | M.O.U.S.9 |

### Attributes
#### group
Required. Specifies the type of devices contained in the profile. Valid values are "Mice" and "Keyboards".

### Child nodes
In the following order:
* One [member node](https://github.com/UserXXX/Claw/wiki/Member-Node), which depends on the tag of this node.
* One [controls node](https://github.com/UserXXX/Claw/wiki/Controls-Node).
* One [shifts node](https://github.com/UserXXX/Claw/wiki/Shifts-Node).
* Any number of [member nodes](https://github.com/UserXXX/Claw/wiki/Member-Node) specifying additional group members (that also depend on the tag of this node).