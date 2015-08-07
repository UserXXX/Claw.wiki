The band nodes appears in two forms: completely empty or to associate a command with a button.

### Example
First variant:

    [band]

Second variant:

    [band=1 command=5e8eb534-9883-465c-aadf-01ccb8398781]

The following documentation is only about the second variant.

### Tag
Required. The index of the band, starting with 1 for the first non empty band from the parent [bands node](https://github.com/UserXXX/Claw/wiki/Bands-Node).

### Attributes
#### command
Required. The [UUID](https://en.wikipedia.org/wiki/Universally_unique_identifier) of the command to associate with the control that is identified by the parents parent node of this node.

### Child nodes
None allowed.