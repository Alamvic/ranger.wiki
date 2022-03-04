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

```bash
git clone -b feature/autotesting git@github.com:pharo-project/opensmalltalk-vm.git
git clone git@github.com:Alamvic/ranger.git
```

### Download the external libraries

Download and unzip libllvm-full.zip and libunicorn.zip from:

- Linux x86-64: https://files.pharo.org/vm/pharo-spur64/Linux-x86_64/third-party/
- OSX x86-64: https://files.pharo.org/vm/pharo-spur64/Darwin-x86_64/third-party/

Install minizinc following it's instructions (https://www.minizinc.org/)

### Get Pharo, load the simulation environment and ranger

```bash
wget -O- https://get.pharo.org/100+vm | bash
./pharo-ui Pharo.image
```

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
	2.1 Unicorn: Execute from a playground `UnicornLibrary uniqueInstance libraryName` with `print it`. It should return the library path
	2.1 LLVM: Execute from a playground `LibLLVMDisassembler uniqueInstance ffiLibraryName` with `print it`. It should return the library path
<img width="528" alt="imagen" src="https://user-images.githubusercontent.com/708322/156740401-9eccfc1e-7557-4cf7-b2aa-90c0a0b1362d.png">

3. Run LLVM disassembler and Minizinc tests in the test runner (see screenshot in https://github.com/Alamvic/ranger/wiki/Quick-Start)

<img width="700" alt="imagen" src="https://user-images.githubusercontent.com/708322/156740235-c52495ef-c07c-4917-bbbd-1572c3e98073.png">


### Running Ranger

Open the test runner, filter packages by `ranger-explorer`, select any of:
 - RARegisterAllocatingCogitTest
 - RASimpleStackBasedCogitTest
 - RAStackToRegisterMappingCogitTest
 - RAPrimitiveAutoTest

And click on `Run Selected`

<img width="697" alt="imagen" src="https://user-images.githubusercontent.com/708322/156739821-e95d9f8e-7e14-4341-a1ba-d64abf67121b.png">

## Step-by-Step Instructions

To reproduce the results of the article, each test class should be run separately:
 - RASimpleStackBasedCogitTest => corresponds to the Simple Stack BC Compiler in Table 2
 - RAStackToRegisterMappingCogitTest => corresponds to the Stack-to-Register BC Compiler in Table 2
 - RARegisterAllocatingCogitTest => corresponds to the Linear-Scan Allocator BC Compiler in Table 2
 - RAPrimitiveAutoTest => corresponds to the Native Methods (primitives) in Table 2

### Claims supported by the artifact (RASimpleStackBasedCogitTest)

- 1308 ran
- 18 errors (20 - 2 curated, see below)

**Curation:** We automatically filtered 170 tests (skipped) that executed tests with wrong frames as described in Section 3.4 (Invalid Frame).
We manually filtered out bytecode 19 from the results in the article.
This is because its failure is caused by missing support in Ranger.
Thus, this means a total of *18* differences.

### Claims supported by the artifact (RAStackToRegisterMappingCogitTest)

- 1308 ran
- 10 errors (12 - 2 curated, see below)

**Curation:** We automatically filtered 170 tests (skipped) that executed tests with wrong frames as described in Section 3.4 (Invalid Frame).
We manually filtered out bytecode 19 from the results in the article.
This is because its failure is caused by missing support in Ranger.
Thus, this means a total of *18* differences.

### Claims supported by the artifact (RARegisterAllocatingCogitTest)

- 1308 ran
- 10 errors (12 - 2 curated, see below)

**Curation:** We automatically filtered 170 tests (skipped) that executed tests with wrong frames as described in Section 3.4 (Invalid Frame).
We manually filtered out bytecode 19 from the results in the article.
This is because its failure is caused by missing support in Ranger.
Thus, this means a total of *18* differences.

### Claims supported by the artifact (RAPrimitiveAutoTest)

- 2024 ran
- 392 differences (488 errors + 4 failures - 100 curated, see below)

**Curation:** We automatically filtered 452 tests (skipped) that executed tests with wrong frames as described in Section 3.4 (Invalid Frame).
We manually filtered out `primitiveAtPut`() from the results in the article.
This is because their failure is caused by missing support in Ranger.
Thus, this means a total of *392* differences.

### Claims to be added in the final article (Result Analysis)

The manual analysis of results and their categorization was *dumped* as issues in the VM repository:

https://github.com/pharo-project/opensmalltalk-vm/issues?q=is%3Aissue+is%3Aopen+label%3Aranger