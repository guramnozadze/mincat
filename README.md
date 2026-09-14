# mincat

A small C11 implementation of a Unix-style file concatenation utility.

## What it demonstrates

- Standard stream handling with `stdin`, `stdout`, and `stderr`
- Sequential processing of multiple input files
- Character-by-character buffered I/O through the C standard library
- Clear failure handling for unreadable files and output errors
- Resource cleanup with explicit file closing
- A minimal CMake configuration for a focused command-line executable

With no file arguments, `mincat` copies standard input to standard output. With file arguments, it writes their contents in order, preserving the stream-oriented behavior of the classic `cat` utility.