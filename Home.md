Welcome to the etar wiki!

### Introduction
The etar library was developed as a project within the scope of the course "Software Engineering Laboratory: Open-Source EiffelStudio" at ETH Zurich, attended by Nicolas Trüssel and supervised by Jocelyn Fiat. The goal of the project was to add archiving support to the Eiffel programming language through a library. During the initial project discussion it was then decided to use the tar archive format and that the library should be written in pure Eiffel (no wrapping of existing solutions). The etar library was written and designed from scratch, since I (Nicolas Trüssel) did not find any existing archiving solutions for Eiffel.

### Functionality
etar supports creating and extracting archives. Currently the ustar and pax archive formats are supported (specification linked below) and only plain files and directories can be added/extracted from archives using the library. Additionally the only storage possibility are uncompressed files on disk.

However, etar was designed to be as extensible as possible, allowing both contributors and users to add support for new archive formats, payload types (e.g. symlinks and hardlinks), and storage backends (e.g. in-memory, compressed files) quite easily. For further information check the pages [[ARCHIVABLE]] and [[UNARCHIVER]] for new payload types,  [[TAR_HEADER_PARSER]] and [[TAR_HEADER_WRITER]] for new archive formats, and [[STORAGE_BACKEND]] for new storage possibilities.

### Resources
- pax specification: http://pubs.opengroup.org/onlinepubs/9699919799/utilities/pax.html