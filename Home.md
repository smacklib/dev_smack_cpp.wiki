# Consuming smack_cpp in your CMake project

Add the following to your CMake project description:

```
include(FetchContent)

FetchContent_Declare(
  smack_cpp
  GIT_REPOSITORY https://github.com/smacklib/dev_smack_cpp.git
  GIT_TAG        v17.1
)

# After the following call, the CMake targets defined by smack_cpp
# will be defined and available to the rest of the build
FetchContent_MakeAvailable(smack_cpp)

```

# Smack Functionality

## Command line parsing (cli support)

See the [source code example](https://github.com/smacklib/dev_smack_cpp/blob/master/examples/cli_hello.cpp)



