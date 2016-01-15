`TAR_UTILS` provides various utility features. This page only mentions the ones that a user might need to implement a custom `ARCHIVER` or `UNARCHIVER`

### needed_blocks
`needed_blocks (n: NATURAL_64): NATURAL_64`

Indicates how many blocks are required to store `n` bytes.

### pad_block
`pad_block (p: MANAGED_POINTER; a_pos, n: INTEGER)`

Pad `n` '%U' characters to `p`, starting at `a_pos`.

### file_set_metadata
`file_set_metadata (a_file: FILE; a_header: TAR_HEADER)`

Set all metadata of `a_file` that `a_header` contains (uid, gid, permissions/mode, mtime). Metatdata that causes errors is ignored.

### file_set_mode
`file_set_mode (a_file: FILE; a_mode: INTEGER)`

Set mode of `a_file`. Silently exits in case of an error.

### file_set_mtime
`file_set_mtime (a_file: FILE; a_mtime: INTEGER)`

Set mtime (last modified) of `a_file` to `a_mtime`. Silently exits in case of an error.

### file_set_uid
`file_set_uid (a_file: FILE; a_uid: INTEGER)`

Set user id to `a_file` to `a_uid`. Silently exits in case of an error.

### file_set_gid
`file_set_gid (a_file: FILE; a_gid: INTEGER)`

Set group id to `a_file` to `a_gid`. Silently exits in case of an error.
