See https://en.wikipedia.org/wiki/Comparison_of_file_systems

# MacOS

Reserved: `:` on disk, in classic Mac OS, and at the Carbon layer in macOS; `/` at the Unix layer in macOS.

# FAT12 - FAT32

Reserved: `0x00-0x1F 0x7F " * / : < > ? \ | + , . ; = [ ]`

(in some environments also: `! @`; DOS 1/2 did not allow `0xE5` as first character)	

# exFAT

Reserved: `0x00-0x1F 0x7F " * / : < > ? \ |	`

# NTFS

Reserved: `0x00-0x1F 0x7F " * / : < > ? \ |	`

# POSIX "Fully portable filenames"

`A–Z a–z 0–9 . _ -`

# ISO 9660

Used on CDs; 8 directory levels max (for Level 1, not level 2,3).

`A–Z 0–9 _ .	`
