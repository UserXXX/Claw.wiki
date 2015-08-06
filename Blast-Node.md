The blast node contains exactly one image to use in the profile.

### Example
        [blast=38ef5a9b-e751-41dd-944a-3e142e8f8cb1
    data<X
    ... image data ...
    >
       ]
Where X is the number of signs used to store the image data in the profile file.

### Tag
Required. A [UUID](https://en.wikipedia.org/wiki/Universally_unique_identifier) used to identify this image. The id must be unique for this image, it is used to refer to this from a command.

### Attributes
#### data
Required. Contains a [Base64](https://en.wikipedia.org/wiki/Base64) encoded [PNG image](https://en.wikipedia.org/wiki/Portable_Network_Graphics). The maximum allowed size is 97x72 pixel. If the icon is larger, the default icon is used (at least on Strike 7).

### Child nodes
None allowed.