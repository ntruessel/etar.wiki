# Test Coverage
This page is for bookkeeping, which features / classes have untested features. Some of them are exported to NONE or features of a deferred class. They are listed here anyway.

## ARCHIVABLE

- [ ] needed_blocks
- [ ] pad

### FILE_ARCHIVABLE
Tested by ARCHIVABLE_TEST_SET

- [ ] write_block_to_managed_pointer
- [ ] write_block_to_new_managed_pointer
- [ ] write_to_managed_pointer
- [x] write_to_new_managed_pointer
- [ ] required_space
- [ ] finished_writing

## OCTAL_UTILS
Tested by OCTAL_UTILS_TEST_SET

- [x] is_octal_natural_16_string
- [x] is_octal_natural_32_string
- [x] is_octal_natural_64_string
- [x] octal_string_to_natural_16
- [x] octal_string_to_natural_32
- [x] octal_string_to_natural_64
- [x] natural_16_to_octal_string
- [x] natural_32_to_octal_string
- [x] natural_64_to_octal_string
- [x] natural_8_to_octal_character
- [x] leading_zeros_count
- [x] truncate_leading_zeros
- [x] pad

## TAR_CONST

No features

## TAR_HEADER
Tested by TAR_HEADER_TEST_SET

- [x] is_setuid / set_setuid
- [x] is_setgid / set_setgid
- [x] is_user_readable / set_user_readable
- [x] is_user_writable / set_user_writable
- [x] is_user_executable / set_user_executable
- [x] is_group_readable / set_group_readable
- [x] is_group_writable / set_group_writable
- [x] is_group_executable / set_group_executable
- [x] is_other_readable / set_other_readable
- [x] is_other_writable / set_other_writable
- [x] is_other_executable / set_other_executable
- [x] filename / set_filename
- [x] mode / set_mode
- [x] user_id / set_user_id
- [x] group_id / set_group_id
- [x] size / set_size
- [x] mtime / set_mtime
- [x] typeflag / set_typflag
- [x] linkname / set_linkname
- [x] user_name / set_user_name
- [x] group_name / set_group_name
- [x] device_major / set_device_major
- [x] device_minor / set_device_minor
- [x] set_from_fileinfo

## TAR_HEADER_PARSER

- [ ] parse_string

### USTAR_HEADER_PARSER
Tested by USTAR_HEADER_TEST_SET

- [x] parsing_finished
- [x] parse_block
- [ ] verify_checksum

## TAR_HEADER_WRITER

### USTAR_HEADER_WRITER
Tested by USTAR_HEADER_TEST_SET

- [ ] write_to_managed_pointer
- [x] write_to_new_managed_pointer
- [x] required_space
- [x] can_write
- [ ] put_string
- [ ] put_natural
- [ ] put_checksum
- [ ] unify_path