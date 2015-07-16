# Disclaimer
**This documentation of the pr0 file format is not official. All information given here has been optained by close inspection of the profile files delivered by MadCatz and produced by their original profile editor.
There is no warranty of any kind, that this documentation is complete and/or correct. You have been warned.**

# File structure
## Encoding
The profile files are UTF-16 encoded in little endian order. It is not known if any other encoding works.

## Nodes
### General structure
The profiles are stored hierarchical in a tree structure. A node consists of the following parts:
* Start symbol ([)
* Node name
* Node tag (optional)
* Attribute list
* Line break
* Child nodes or data attribute
* End symbol (])

Example:

    [member=ad4560db-1749-405c-a571-b09790fd7fc4 name='Cyborg R.A.T.9' shortname='Cyborg R.A.T.9']

The nodes name is "member", its tag is "ad4560db-1749-405c-a571-b09790fd7fc4". If there is no tag value, the "=value" part is omitted. The node has two attributes: "name" and "shortname", separated from their values by '='. If any attribute value (including the tag value) contains a character that would break the document structure, the value is surrounded by ', if not, these can be omitted.

If there are no child nodes, the end symbol is written on the same line behind the value assignment of the last attribute.

    [mouseaxis=0x00010030 name='X Axis']

Where X is the length of the data (see below for details).

If the node contains child nodes the end symbol is placed behind the end symbol of the last child node.

    [mousepointer=0x00010030 name=Cursor
      [mouseaxis=0x00010030 name='X Axis']
      [mouseaxis=0x00010031 name='Y Axis']]

If the node is a data node, the end symbol is placed in the next line and indented one space less than the start symbol.

       [[blast=98d35493-f4dc-439e-bedc-060d3ae00449
    data<X
    ... some data ...
    >
      ]

Each child node is indented for two spaces.

**Be aware:** Nodes do **not** have any text values. The only way to store information (except the tree structure itself) is using attributes.

### Data nodes
Data nodes are nodes that contain a special attribute, the "data" attribute. Data nodes are not allowed to have any attributes except the data attribute and their tag. They are not allowed to have any child nodes.
An example for a data node is:

       [[blast=98d35493-f4dc-439e-bedc-060d3ae00449
    data<X
    ... some data ...
    >
      ]

X is the length of the data including line breaks and carriage returns (\n and \r). Each data line consists of 76 charcaters plus carriage return and newline. The whole data<...> block is not indented, only the other lines are indented.

# Document structure
The document can be divided into three different parts:
* Controller declarations - The controllers this profile is applicable for. The controllers controls (buttons, etc.) are declared here and the commands (see below) are assigned to these controls. Each controller is a group of similar hardware devices (meaning they have the same controls).
* Command declarations - The commands and macros in the profile.
* Blast declarations (optional) - The icons of the profiles, as not all hardware devices support showing icons this is only applicable for some devices, but icon references from a command do not break the profile for devices that can't show them.

All this is wrapped by a document node, the [Profile Node](https://github.com/UserXXX/Claw/wiki/Profile-Node).