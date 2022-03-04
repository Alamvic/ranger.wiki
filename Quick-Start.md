# Interpreter-guided Differential JIT Compiler Unit Testing

## Getting Started Guide

Our solution is implemented as a tool called Ranger, available in github (https://github.com/Alamvic/ranger/) that runs on top of Pharo 10. Ranger tests the Pharo VM on it's simulation environment: a single machine can test different architectures.
Thus, evaluating ranger requires downloading/installing the following artifacts:
  - Ranger itself
  - the Pharo VM source code and the Pharo IDE
  - the LLVM disassembler dynamic library with support for at least x86 and ARM32
  - the Unicorn machine simulator dynamic library
  - the minizinc constraint solver (https://www.minizinc.org/)

Below we provide installation instructions for installing these components on a clean directory.
We provide instructions for Linux and OSX X86-64, for which we provide pre-compiled binaries of the required dynamic libraries.

### Clone the source code

git clone -b feature/autotesting git@github.com:pharo-project/opensmalltalk-vm.git
git clone git@github.com:Alamvic/ranger.git

### Download the external libraries

Download and unzip libllvm-full.zip and libunicorn.zip from:

- Linux x86-64: https://files.pharo.org/vm/pharo-spur64/Linux-x86_64/third-party/
- OSX x86-64: https://files.pharo.org/vm/pharo-spur64/Darwin-x86_64/third-party/

Install minizinc following it's instructions (https://www.minizinc.org/)

### Get Pharo, load the simulation environment and ranger

wget -O- https://get.pharo.org/100+vm | bash
./pharo-ui Pharo.image

Once in the IDE, open a playground from the menu (Browse>Playground).
Copy the following code snipped, click on the Play button and wait until it finishes

```smalltalk
Metacello new
  baseline: 'VMMaker';
  repository: 'gitlocal://./opensmalltalk-vm';
  load;
  lock.
Metacello new
  baseline: 'Ranger';
  repository: 'gitlocal://./ranger';
  load;
  lock.
```

### Verify everything is ok

1. Check minizinc is in the path (e.g., `minizinc --version` from the terminal should returna  version)
2. Check that Pharo finds the libraries
	2.1 Unicorn: Execute from a playground `UnicornLibrary uniqueInstance libraryName` should return the library path
	2.1 LLVM: Execute from a playground `LibLLVMDisassembler uniqueInstance ffiLibraryName` should return the library path
3. Run LLVM disassembler and Minizinc tests in the test runner (see screenshot in )

### Running Ranger

Open the test runner, filter packages by `ranger-explorer`, select any of:
 - RARegisterAllocatingCogitTest
 - RASimpleStackBasedCogitTest
 - RAStackToRegisterMappingCogitTest
 - RAPrimitiveAutoTest

And click on `Run Selected`

<img width="697" alt="imagen" src="https://user-images.githubusercontent.com/708322/156739821-e95d9f8e-7e14-4341-a1ba-d64abf67121b.png">


## Step-by-Step Instructions
