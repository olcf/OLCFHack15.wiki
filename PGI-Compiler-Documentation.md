### Default version on Chester/Titan
15.7

### Using Dave Norton's 15.9 version
Source modules from Norton's dir `setenv MODULEPATH ${MODULEPATH}:~norton/.modules`
Type `module switch pgi/15.9.lustre`

### Combining pgi & gnu compilers
pgcpp has a different name-mangling scheme than g++, however pgc++ can link g++-compiled object files. See https://www.pgroup.com/support/interlan.htm#pgiCpp2gpp


### Creating a Call Graph with PGI
Compile the whole program with the flag "-Mipa=cg" and view the call graph using the "pgicg" utility.   C++ can be a bit difficult to read due to name managing and the depth of calls.

