zar 1 "December 2026" zar "User Manuals"
========================================

# NAME

zar \- ZAR archive tool (zarc, zarg, zarmount, zarmcp, zcopy)

# SYNOPSIS

**zarc** *COMMAND* [*OPTIONS*] [*PATH* ...]

**zarg** [*ARCHIVE*]

**zarmount** *ARCHIVE* *MOUNTPOINT*

**zarmcp** [*OPTIONS*]

**zcopy** [*OPTIONS*] *SOURCE* *DESTINATION*

# DESCRIPTION

ZAR is a modern replacement for tar/zip/7z with fast parallel zstd compression,
instant random access, commit-based history, deduplication, FUSE mounting
and streaming support.

This package provides five commands:

**zarc**
:   Command-line archiver: create, add, remove, extract, list, info, grep,
    join, encrypt, decrypt, check, convert, meta, rename, remove-commits.

**zarg**
:   GTK/egui desktop archive manager with drag-and-drop, file preview, and
    commit history browser.

**zarmount**
:   Mount a ZAR archive as a read-only FUSE filesystem.

**zarmcp**
:   MCP server for AI clients to inspect and manage ZAR archives.

**zcopy**
:   Network copy tool: sync missing/newer files or send a complete packed
    archive.

# EXAMPLES

Create an archive:

    zarc create backup.zar documents/

Add files later:

    zarc add backup.zar new-file.txt

List contents:

    zarc list backup.zar

Extract all files:

    zarc extract backup.zar

Extract only text files:

    zarc extract backup.zar --include '*.txt'

View history:

    zarc info backup.zar

Open the GUI:

    zarg backup.zar

Mount as a read-only FUSE filesystem:

    mkdir /mnt/zarmount
    zarmount backup.zar /mnt/zarmount

# DOCUMENTATION

Full documentation: <https://nsh.dev/docs/zar>

CLI guide: <https://github.com/brmmm3/zar-rs/tree/master/zarlib-cli>

# SEE ALSO

**zarc**(1), **zarg**(1), **zarmount**(1), **zarmcp**(1), **zcopy**(1)

# AUTHOR

Martin Bammer (mrbm74@gmail.com)

# LICENSE

Copyright (c) 2026 Martin Bammer. Licensed under MIT OR Apache-2.0.
