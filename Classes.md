# Header
## TAR_HEADER
`TAR_HEADER` abstracts the information a tar header contains. These are
* Filename
* Permissions
* Type
* Size
* Name of link target
* Last modification time
* User ID and name
* Group ID and name
* Major device node number
* Minor device node number

Note that some of these fields make only sense for certains filetypes

## TAR_HEADER_WRITER
`TAR_HEADER_WRITER` provides an interface for classes that are able to write `TAR_HEADER` objects to a `MANAGED_POINTER`. The reason to choose `MANAGED_POINTER` over `FILE` is, that this provides more flexibility (e.g. in-memory archiving)

### USTAR_HEADER_WRITER
An effective `TAR_HEADER_WRITER` subclass that writes a `TAR_HEADER` in the ustar-format. This has some implications, including
* Filenames must be shorter that 255 characters (256 under special conditions)
* Link target names must be shorter than 100 characters

### PAX_HEADER_WRITER
An effective `TAR_HEADER_WRITER` subclass that writes a `TAR_HEADER` in the pax-format. This overcomes the ustar limitations at the cost of an additional header + payload.

## TAR_HEADER_PARSER
`TAR_HEADER_PARSER` provides an interface for classes that are able to parse `TAR_HEADER` objects from a `MANAGED_POINTER`. Since encoded header information can be of arbitrary size (e.g. pax extended headers), this contains a flag that indicates whether the current parsing step has finished.

### USTAR_HEADER_PARSER
Parser for headers in the ustar header format. Since ustar headers are always only one block, the mentioned flag is always `True`

### PAX_HEADER_PARSER
Parser for headers in the pax header format. Since the pax header format can contain arbitrary metadata, all metadata that is unsupported is ignored (for supported metatdata see [`TAR_HEADER`](#tar_header))

# Archiving
## ARCHIVABLE
`ARCHIVABLE` provides an interface for archivable objects. Each `ARCHIVABLE` subclass has to define a function that writes its content to a `MANAGED_POINTER`. So `ARCHIVABLE` is a superclass for wrappers that allow to archive arbitrary objects.

## UNARCHIVER
`UNARCHIVER` serves as a common ancestor of classes that allow to unarchive payload. Each subclass has to implement
the `unarchive_block` feature that takes a block (a `MANAGED_POINTER`) and unarchives it (doing nothing for archive entries that are header only), `can_unarchive` which indicates whether this class can unarchive payload blocks that belong to the given header and `do_internal_initialization` which can be used to initialize all internally used attributes (but nothing else).

### How to use it
Given a large archive, one first has to parse the header. If the header can be unarchived by the given `UNARCHIVER` (test it with `can_unarchive`) a client calls `initialize` which will e.g. open a file for writing or do other necessary steps that need to be done before payload can be unarchived. Now the client passes the payload blockwise to the `UNARCHIVER` which will unarchive it (for files it will just write it to the file) until the `unarchiving_finished` flag becomes `True`. Now the client can continue with the next entry in the archive.

# Miscellaneous
## OCTAL_UTILS
* Provides utilities for converting numeric types to strings in octal representation
* Provides utilities for converting strings that contain the representation of octal numerals to numeric types
* Provides some utilities for prepending `'0'` characters to a string, truncate them and counting them

## TAR_CONST
* Contains all constants that are defined and used by the tar standard
  * Offsets and lengths of header fields
  * Block size
  * Typeflags 
  * Bitmasks for filemode