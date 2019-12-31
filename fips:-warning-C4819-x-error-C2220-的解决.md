# fips: warning C4819 x error C2220 的解决

## Visual Studio 中的编译情况

> Severity	Code	Description	Project	File	Line	Suppression State
> Warning	C4819	The file contains a character that cannot be represented in the current code page (936). Save the file in Unicode format to prevent data loss (compiling source file E:\SourceCode\fips-workplace\lua-5.1.4\src\lgc.c)	lua-5.1.4-lib	e:\sourcecode\fips-workplace\lua-5.1.4\src\lgc.h	1	
> Error	C2220	warning treated as error - no 'object' file generated	lua-5.1.4-lib	E:\SourceCode\fips-workplace\lua-5.1.4\src\llex.c	1	

## 分析

warning C4819 是因为源码中存在中文注释，解决方案大多是（遍历）修改文件的字符编码格式blabla。但是毕竟这个是warning，改不改都不重要。cp936/utf-8文件的中文注释，也避免不了。

我们看error C2220，官方解释是因为某个编译选项告诉编译器，一旦出现warning就把它当成error处理。

> /WX tells the compiler to treat all warnings as errors. Because an error occurred, no object or executable file was generated.
> 
> This error only appears when the /WX flag is set and a warning occurs during compilation. To fix this error, you must eliminate every warning in your project.

/W开头的编译选项都和warning有关

# Visual Studio 中修改

Configure Properties -> C/C++ -> General -> Treat Warning As Errors

这里只保证了VS编译没问题，fips build 还是会重现

# fips 中修改

打开文件
fips/cmake-toolchains/windows.cmake

```
set(CMAKE_CXX_FLAGS "${FIPS_VS_EXCEPTION_FLAGS} /MP /WX /TP /DWIN32")
set(CMAKE_C_FLAGS "/MP /WX /TC /errorReport:queue /DWIN32")
```

这两项是C/C++工程的编译选项，将/WX修改为/WX-

fips build 编译成功

# better way

首先声明，/WX 是 MSVC 的编译参数，以上的问题仅出现在 windows 端。

fips 在 cmake-toolchains/windows.cmake 设定了默认的编译参数，在 cmake/fips_windows.cmake 中提供了一套关于 warning 的 API

```
macro(fips_vs_warning_level level)
    if (FIPS_MSVC)
        set(CurCompileFlags "${CurCompileFlags} /W${level}")
    endif()
endmacro()

macro(fips_vs_disable_warnings warnings)
    if (FIPS_MSVC)
        foreach (warning ${ARGV})
            set(CurCompileFlags "${CurCompileFlags} /wd${warning}")
        endforeach()
    endif()
endmacro()
```

直接用 fips 支持的功能不香么？（尽量不要改 fips 底层代码）

```cmake
fips_begin_lib(lua-5.1.4-lib)
    fips_vs_disable_warnings(4819)
```

注意这里的${warning}是ID，不是Level。然后编译通过。