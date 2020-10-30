The aim of this section is to provide a description of different C++ features supported in Embox and how they can be enabled and used.

### Basic C++ support

This setup is extremely small - you will get the very basic C++ support including `new`, `delete`, and inheritance. Libc will be accessible as well, such as \<cstdio\>, \<cstdlib\>, etc. But no exceptions or STL will be available.

To enable this add the following flags in build.conf:
```
CXXFLAGS += -fno-rtti
CXXFLAGS += -fno-exceptions
```
And mods.conf:
```
    include third_party.lib.libgcc_toolchain
    include embox.lib.cxx.libsupcxx_standalone
```

### Exceptions

To use exceptions, make sure there are no flags `-fno-rtti`, `-fno-exceptions` in build.conf!
```
//CXXFLAGS += -fno-rtti
//CXXFLAGS += -fno-exceptions
```

There are currently two ways to enable exceptions in Embox:

1. Use `libsupc++.a` from your toolchain (gcc compiler). Use the following setup for this purpose:
```
    include third_party.lib.libgcc_toolchain
    include third_party.lib.libsupcxx_toolchain
```
2. Build libsupc++.a as a part of GCC within Embox. Use the following setup for this purpose:
```
    include third_party.gcc.libgcc
    include third_party.gcc.libsupcxx
```

### STL (Standard Template Library)

There are currently several ways to enable STL support in Embox:

1. [STLport](http://www.stlport.org/). This library isn't updated since 2008, so it can be used for older STL versions only. But if your application uses only older STL you can give a try:
```
include third_party.STLport.libstlportg
```
2. Building GCC from sources within Embox. This method is the widest one, it enables full STL support including even `std::thread` and `std::mutex`. But it takes a relatively long time to build (comparing to other methods). But once more, if you need `std::thread` or `std::mutex` this is the only solution.
```
include third_party.gcc.libstdcxx
```
3. (tested for `arm-none-eabi-gcc` only). You can also use STL support from your toolchain (`libstdc++.a` library). It's much faster than building GCC, but there is no `std::thread` or `std::mutex` support.
```
    include third_party.lib.libstdcxx_toolchain
    @Runlevel(0) include third_party.lib.newlib_compat.reent
```

### Boost

[Boost](https://www.boost.org/) can be used only in the following setup:

```
    include third_party.gcc.libgcc
    include third_party.gcc.libsupcxx
    include third_party.gcc.libstdcxx
    include third_party.boost.libs
```

### Summary

Your final C++ setup really depends on what you want from C++. You can find `c++_demo` templates in Embox's templates/ folder and try described setups.