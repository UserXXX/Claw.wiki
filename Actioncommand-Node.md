The actioncommand node is a container for the actions that shall be executed by the hardware driver when using a associated device control. **Warning:** This node does not contain association information to a hardware control. This is done in the shift node and its children.

### Example
    [actioncommand=5e8eb534-9883-465c-aadf-01ccb8398781 name='Interface - Achievements' icon=0f0a9a58-a6b0-4b1f-acb6-311bdc4efb05
    ... child nodes ...]

### Tag
Required. A [UUID](https://en.wikipedia.org/wiki/Universally_unique_identifier) used to identify this command. The id must be unique for this command, it is used to refer to this from a band node.

### Attributes
#### name
Required. The name of the command.

#### icon
Optional. Specifies the [UUID](https://en.wikipedia.org/wiki/Universally_unique_identifier) of a [blast node](https://github.com/UserXXX/Claw/wiki/Blast-Node) and thus associates an icon with this command.

### Child nodes
Actioncommand nodes appear in two variants: simple and advanced.

#### Simple
Exactly one [actionblock node](https://github.com/UserXXX/Claw/wiki/Actionblock-Node) without a type attribute (the default will be used, what is "pressed").

#### Advanced
Exactly three [actionblock nodes](https://github.com/UserXXX/Claw/wiki/Actionblock-Node):
* The first one has no type attribute set (see simple)
* The second has the type attribute set to "repeat"
* The third has the type attribute set to "release"