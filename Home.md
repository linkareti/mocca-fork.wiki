# Changes

This fork of [MOCCA](https://git.egiz.gv.at/mocca/) expands the `smcc` module by adding support for extra functionalities and new versions of the Portuguese and Belgian eID cards. Though most of the focus is on the Portuguese Citizen Card.

Currently, the following additions have been made:
* Support for newer versions of the Portuguese Citizen Card
* Support for obtaining sub-CA certificates from cards (currently only implemented for PT and BE eID cards)
* Support for obtaining owner data from cards, e.g. user data, address, etc... (currently only implemented for PT and BE eID  cards)

# Building

The original project is hard to build outside of its original environment. Depending on your own environment you might find issues regarding either dependencies or the compiler itself.

## Dependencies

To build the `smcc` module you'll need access to the `iaik.moa:iaik_jce_full_signed:5.52_MOA` artifact. Currently, it's unclear if this artifact is available in any public repository. However, you can obtain the stand-alone jar `iaik_jce_full_signed-5.52_MOA.jar` in some places on the Internet. After that, you can either import it into your local or your organization's repository and the maven build should succeed.

## Compiler

The project is currently set up to fork a new process for the code compilation. Unfortunately, it expects the executable it calls to be named `javac.exe` which does not work in Unix or MacOS systems. There's two ways to fix this, either edit the main POM and change the executable name or got into your JDK directory and create a link to `javac` named `javac.exe`.