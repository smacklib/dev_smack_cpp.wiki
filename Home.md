# Consuming smack_cpp in your CMake project

Use CMake version 3.11 or better and add the following to your CMake project description:
```
include(FetchContent)

FetchContent_Declare(
  smack_cpp
  GIT_REPOSITORY https://github.com/smacklib/dev_smack_cpp.git
  GIT_TAG        v17.x
)

FetchContent_MakeAvailable(smack_cpp)
```
This dynamically downloads the version defined by ``GIT_TAG``of *smack_cpp* from GitHub.  The value for `GIT_TAG` is normally the [latest release available from GitHub](https://github.com/smacklib/dev_smack_cpp/releases), the release page documents the necessary version tag.

After the call to ``FetchContent_MakeAvailable``, the CMake targets defined by *smack_cpp* will be available to the rest of the build. This can be used in link dependencies like shown below:

```
target_link_libraries(yourTarget
    smack_cpp
)
```

# Smack Functionality

## Command line parsing (cli support)

Support for implementing a command line application, also known as CLI, is an important part of smack.

The concept is to map a command line to an operation implemented in C++, hiding and simplifying as much as possible the needed implementation details from the coder.  This includes:
* Subcommands are supported and mapped to operations, either to free functions or to instance operations of an object.
* Parameter type conversion is performed automatically and results in an understandable error message if an error occurs.
* The C++ primitive types are mapped out-of-the-box, custom type conversions can be easily added.
* Error handling is based on C++ exceptions and results in end-user compatible messages.
* A command help page is automatically generated and printed if a command is called without a parameter or with a single ``?``as a parameter.

See the [source code example](https://github.com/smacklib/dev_smack_cpp/blob/master/examples/cli_hello.cpp)



