This describes development setup and platform specifics.

# Mac

After downloading smack_cpp source the `cmakeMac.src` script to generate a Makefile-based project.  Note that due to the age of my Mac this project uses the gcc compiler installed by `brew install gcc`.  Here is [the rest of the story](https://github.com/smacklib/dev_smack_cpp/issues/70).  On newer Macs with XCode installed remove the overrides of the C++ and C compiler.  


# Windows

After downloading smack_cpp execute the `cmakeWindowsVc.bat` script to generate a Visual C++ project.

