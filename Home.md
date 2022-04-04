# Compiler requirements
* If `gcc` is used with `smack::cpp` make sure that the version of `gcc` is at least 11.1.0.  Version 9.3.0 does not support [`std::from_char`](https://en.cppreference.com/w/cpp/utility/from_chars) for floating point types, a feature that `smack::cpp` uses ([See...](https://github.com/smacklib/dev_smack_cpp/issues/98)).  [Installation of gcc 11 on Ubuntu](https://lindevs.com/install-gcc-on-ubuntu/).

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

* [Command line parsing (smack::cli)](https://github.com/smacklib/dev_smack_cpp/wiki/smack::cli-user's-guide)



