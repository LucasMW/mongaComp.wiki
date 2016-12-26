## Get Started
First you may set the environment:


***
get Clang

MongaComp Requires clang or another llvm compiler.

(Such as llc)

***
get MongaComp

* Download MongaComp
 
or

* Clone and Build MongaComp
Requirements to Build:
 * C compiler
 * make
 * flex
 * bison
 * bash

$ git clone https://github.com/LucasMW/mongaComp/

$ cd mongaComp

$ make

$ make test

If all tests were ok, it should be ok

*** 

Set mongaComp in your shell
and test it.



    void main() {
       @"Hello World!\n";
    }

$ mongaC hello.monga

$./a.out

Hello World!

$

If those were your results everything is working




