#Welcome to the torgo wiki!

Torgo is a [Logo](https://en.wikipedia.org/wiki/Logo_(programming_language)) interpreter written in Java.  It uses [ANTLR](http://www.antlr.org/) as a language parser and for lexical analysis.  The parsed scripts are then walked to interpret the commands.

Torgo is built using Java8 (use of lamba for personal learning).

Some goals for Torgo are to allow users to:
* to learn to program
* to learn how machines execute programs
* to modify/add languages to change behaviors

This project was inspired by [Tortue](http://tortue.sourceforge.net/).

## Languages
Torgo currently supports logo; jvmBasic and lisp are in development.  The version of logo supported is mostly a super-set of common commands.

### Compile and Run
 1. `mvn clean package`
 2. `java -jar target/torgo-1.0-SNAPSHOT.jar`

### Install
* [Ubuntu](https://launchpad.net/~matt-aguirre/+archive/ubuntu/ppa)
* [Windows](https://www.dropbox.com/s/qzg1uzxivm5shxo/Torgo-1.0-SNAPSHOT-windows-installer.exe?dl=0)