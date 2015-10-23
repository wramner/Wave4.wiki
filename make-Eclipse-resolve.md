This instruction only applies to Eclipse projects of type Executable. For makefile projects you instead have to modify the... ...makefile!

To make Eclipse compile using C++14 standard do the following:

Right click your project and select "Properties". Expand "C/C++ Build", select "Settings" and finally select "GCC C++ Compiler and Dialect". Here enter -std=c++14 in the "Other dialect flags" window. Click OK.

You should now be good.

/Jox
