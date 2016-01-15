Archives
========

The etar library uses the [pax][posix08/pax] and [ustar][posix08/pax] format for its archives. This section contains a tiny summary of these formats.

An archive ultimately is a series of blocks, each block consisting of 512 bytes. The last two blocks indicate the end of the archive and contain only zero bytes. All other blocks form entries. An entry consists of exactly one header block, followed by zero or more payload blocks. The exact number of payload blocks depends on the contents of the header block.

Space for a schematic

Header blocks
-------------

Header blocks contain metadata about the following payload blocks, like for example:
* filename
* type (directory, regular file, ...)
* owner name

and more. For a detailed description of the header format see [the corresponding section in the pax specification][posix08/pax-ustar header]


Errors
======

TODO

### Utility Features

When implementing custom `ARCHIVER`s and `UNARCHIVER`s one can use all features from `TAR_UTILS` (see [[TAR_UTILS]])


[posix08/pax]: http://pubs.opengroup.org/onlinepubs/9699919799/utilities/pax.html
[posix08/pax-ustar header]: http://pubs.opengroup.org/onlinepubs/9699919799/utilities/pax.html#tagtcjh_28