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
`UNARCHIVER` provicdes an interface for a facility that allows unarchiving a certain type of archive entries. Each subclass has to define a function that accepts a `MANAGED_POINTER` and unarchives it (e.g. by storing the payload to some internal attribute, writing it to disk, ignoring it ...). Since we do not know the size of the area that has to be unarchived in advance (by reading the header we could get some hints), each `UNARCHIVER` has to set a flag that indicates whether it finished the current unarchiving step. As long as this flag is not set, the facility holding the whole archive should hand the `UNARCHIVER` the next block of data (in a `MANAGED_POINTER`).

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