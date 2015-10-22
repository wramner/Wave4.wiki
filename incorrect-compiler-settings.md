By default the compiler and indexer does not now of C++14. This may lead to both compilation errors as well as errors incorrectly indicated in the source code.

To fix the compiler to use C++14 (only applies to an Execuitable project - not makefile)
Right click the project and select Properties. Expand C/C?? Build and seelct Settings and finally GCC C++ Compiler and Dialect. Here enter -std=c++14 in the "Other dialect flags" window. Click OK.

To fix the parser to handle C++14 specific code (all C++ projects)
Right click the project and select "Properties". "Expand C/C++ General" and select "Preprocessor Include Paths, Macros etc.". Select the "Providers" tab and click "CDT GCC Built-in Compiler Settings [Shared]". Now uncheck the box "Use global provider shared between projects" and then click "Move up" until the selected row is at the top. Finally, in the field "Command to get compiler specs" squeeze in -std=c++14 just before "${INPUTS}". Click OK. Now right click the project and select "Index" -> "Rebuild" followed by "Index" -> "Freshen all files". You are now done!
