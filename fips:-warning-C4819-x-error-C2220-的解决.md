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

## fips_vs_disable_warnings 不会总是立即生效的

这个问题去看 `macro(fips_vs_disable_warnings warnings)` 和四大模块的闭合函数实现就知道了

1. fips_end_module
2. fips_end_lib
3. fips_end_sharelib
4. fips_end_app

fips_vs_disable_warnings 的工作紧紧是将参数 warnings 一个个拼接到名为 CurCompileFlags 的变量尾部。

fips_end_xxx 才真正使得 CurCompileFlags 变量在 CMAKE_C_FLAGS 起作用，它的方式是调用 `macro(fips_vs_apply_options target)`

所以面对 fips_begin_xxx/fips_end_xxx 闭环外的环境，想修改 CMAKE_C_FLAGS 参数得使用别的方式。

比如对于 curl 这个项目，大部分开关是在 curl/CMakeLists.txt 中设置，然后在 curl/src/CMakeLists.txt 才建立可执行程序项目 curl，在 curl/lib/CMakeLists.txt 中建立库项目 libcurl。curl/CMakeLists.txt 又会执行一些编译模板函数来测试文件、符号是否存在，这时候就需要为编译忽略掉一些warning。

```
fips_vs_disable_warnings(4273)
set(CMAKE_C_FLAGS "${CMAKE_C_FLAGS} ${CurCompileFlags}")
```

其中 warning C4273 在 /WX 环境下会阻碍 curl_cv_func_recv_test curl_cv_func_send_test 的编译测试。