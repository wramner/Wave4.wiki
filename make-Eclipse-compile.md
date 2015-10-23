To make Eclipse resolve names specific to C++11/C++14to use C++14 the steps below must be performed.

Right click your project and select "Properties". Expand "C/C++ General" and select "Preprocessor Include Paths, Macros etc.". Select the "Providers" tab and click "CDT GCC Built-in Compiler Settings [Shared]". Now uncheck the box "Use global provider shared between projects" and then click "Move up" several times until the selected row is at the very top. Finally, in the field "Command to get compiler specs" squeeze in -std=c++14 just before "${INPUTS}". Click OK. Now right click the project and select "Index" -> "Rebuild" followed by "Index" -> "Freshen all files".

Wait a few second and the ticks are history!
