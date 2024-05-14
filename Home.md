# Welcome to the OliOS wiki!

_I'll try to document here all the steps I did for OliOS._

## Environment Setup

### Cross Compiler

_To compile OliOS (and any OS), we need to have a cross compilers (a compiler able to compile our OS from our host OS without using any dependencies from the host OS. That's why we need to setup a "standalone" compiling toolchain.
The cross compiler toolchain needs those three tools:_

* BinUtils

* BinUtils GDB

* GCC
