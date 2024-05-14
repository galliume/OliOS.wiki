# Cross Compiler

_To compile OliOS (and any OS), we need to have a cross compilers (a compiler able to compile our OS from our host OS without using any dependencies from the host OS. That's why we need to setup a "standalone" compiling toolchain.
The cross compiler toolchain needs those three tools: Binutils, Binutils GDB and GCC_

_First, you need to prepare your folders. Don't try to install your cross compiler in /usr/bin, this is not meant to replace your local compiler at all. It will not be compatible as we will target a different platform (yours!)_

_For example, you can create an "opt" folder in your home, with a cross directory (where your cross compiler bin will be) and a src directory where you will clone the binutils, binutils gdb and gcc sources:_

`mkdir ~/opt`

`mkdir ~/opt/cross`

`mkdir ~/opt/src`

_Then you can clone the different sources:_

`cd ~/opt/src`

`git clone git://sourceware.org/git/binutils`

`git clone git://sourceware.org/git/binutils-gdb.git`

`git clone git://gcc.gnu.org/git/gcc.git`

## Binutils

## Binutils GDB

## GCC