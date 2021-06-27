# Consuming smack_cpp in your CMake project

Use CMake version 3.11 or better and add the following to your CMake project description:
```
include(FetchContent)

FetchContent_Declare(
  smack_cpp
  GIT_REPOSITORY https://github.com/smacklib/dev_smack_cpp.git
  GIT_TAG        v17.1
)

FetchContent_MakeAvailable(smack_cpp)
```
This dynamically downloads the version defined by ``GIT_TAG``of *smack_cpp* from GitHub.

After the final call to ``FetchContent_MakeAvailable``, the CMake targets defined by *smack_cpp* will be available to the rest of the build.

# Smack Functionality

## Command line parsing (cli support)

See the [source code example](https://github.com/smacklib/dev_smack_cpp/blob/master/examples/cli_hello.cpp)



