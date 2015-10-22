If you pull from the repository and the .cproject disappears the project will no longer be treated as a C++ project and several functions no longer work.

Solution:
Right click the project and select "New" -> "Convert to a C/C++ project (Adds C/C++ Nature)"

If this does not help:
Even though the project is now a C++ project its not a CDT project and some functions still not work.

Solution:
Copy a .cproject file from another project 