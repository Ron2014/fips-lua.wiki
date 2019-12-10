# fips: undefined reference to `xxx’的解决

## linux 端编译的问题

是的，如果只是 ./fips gen 构建项目，不会出现什么问题。问题出在构建+编译 ./fips build的时候

```
...
liblua-5.3.5-lib.a(lmathlib.c.o): In function `math_sin':
/home/ron/fips-workplace/fips-lua/lua-5.3.5/src/lmathlib.c:51: undefined reference to `sin'
liblua-5.3.5-lib.a(lmathlib.c.o): In function `math_cos':
/home/ron/fips-workplace/fips-lua/lua-5.3.5/src/lmathlib.c:56: undefined reference to `cos'
liblua-5.3.5-lib.a(lmathlib.c.o): In function `math_tan':
/home/ron/fips-workplace/fips-lua/lua-5.3.5/src/lmathlib.c:61: undefined reference to `tan'
liblua-5.3.5-lib.a(lmathlib.c.o): In function `math_asin':
/home/ron/fips-workplace/fips-lua/lua-5.3.5/src/lmathlib.c:66: undefined reference to `asin'
liblua-5.3.5-lib.a(lmathlib.c.o): In function `math_acos':
/home/ron/fips-workplace/fips-lua/lua-5.3.5/src/lmathlib.c:71: undefined reference to `acos'
liblua-5.3.5-lib.a(lmathlib.c.o): In function `math_atan':
/home/ron/fips-workplace/fips-lua/lua-5.3.5/src/lmathlib.c:78: undefined reference to `atan2'
liblua-5.3.5-lib.a(lmathlib.c.o): In function `math_floor':
/home/ron/fips-workplace/fips-lua/lua-5.3.5/src/lmathlib.c:109: undefined reference to `floor'
liblua-5.3.5-lib.a(lmathlib.c.o): In function `math_ceil':
/home/ron/fips-workplace/fips-lua/lua-5.3.5/src/lmathlib.c:120: undefined reference to `ceil'
liblua-5.3.5-lib.a(lmathlib.c.o): In function `math_fmod':
/home/ron/fips-workplace/fips-lua/lua-5.3.5/src/lmathlib.c:138: undefined reference to `fmod'
liblua-5.3.5-lib.a(lmathlib.c.o): In function `math_modf':
/home/ron/fips-workplace/fips-lua/lua-5.3.5/src/lmathlib.c:157: undefined reference to `ceil'
/home/ron/fips-workplace/fips-lua/lua-5.3.5/src/lmathlib.c:157: undefined reference to `floor'
liblua-5.3.5-lib.a(lmathlib.c.o): In function `math_sqrt':
/home/ron/fips-workplace/fips-lua/lua-5.3.5/src/lmathlib.c:167: undefined reference to `sqrt'
liblua-5.3.5-lib.a(lmathlib.c.o): In function `math_log':
/home/ron/fips-workplace/fips-lua/lua-5.3.5/src/lmathlib.c:183: undefined reference to `log'
/home/ron/fips-workplace/fips-lua/lua-5.3.5/src/lmathlib.c:188: undefined reference to `log2'
/home/ron/fips-workplace/fips-lua/lua-5.3.5/src/lmathlib.c:191: undefined reference to `log10'
/home/ron/fips-workplace/fips-lua/lua-5.3.5/src/lmathlib.c:193: undefined reference to `log'
/home/ron/fips-workplace/fips-lua/lua-5.3.5/src/lmathlib.c:193: undefined reference to `log'
liblua-5.3.5-lib.a(lmathlib.c.o): In function `math_exp':
/home/ron/fips-workplace/fips-lua/lua-5.3.5/src/lmathlib.c:200: undefined reference to `exp'
liblua-5.3.5-lib.a(lobject.c.o): In function `numarith':
/home/ron/fips-workplace/fips-lua/lua-5.3.5/src/lobject.c:110: undefined reference to `pow'
/home/ron/fips-workplace/fips-lua/lua-5.3.5/src/lobject.c:111: undefined reference to `floor'
/home/ron/fips-workplace/fips-lua/lua-5.3.5/src/lobject.c:115: undefined reference to `fmod'
liblua-5.3.5-lib.a(lvm.c.o): In function `luaV_tointeger':
/home/ron/fips-workplace/fips-lua/lua-5.3.5/src/lvm.c:99: undefined reference to `floor'
liblua-5.3.5-lib.a(lvm.c.o): In function `luaV_execute':
/home/ron/fips-workplace/fips-lua/lua-5.3.5/src/lvm.c:1001: undefined reference to `fmod'
/home/ron/fips-workplace/fips-lua/lua-5.3.5/src/lvm.c:1016: undefined reference to `floor'
/home/ron/fips-workplace/fips-lua/lua-5.3.5/src/lvm.c:1026: undefined reference to `pow'
collect2: error: ld returned 1 exit status
lua-5.3.5/CMakeFiles/lua-5.3.5-interpreter.dir/build.make:95: recipe for target '/home/ron/fips-workplace/fips-deploy/fips-lua/linux-make-debug/lua-5.3.5-interpreter' failed
make[2]: *** [/home/ron/fips-workplace/fips-deploy/fips-lua/linux-make-debug/lua-5.3.5-interpreter] Error 1
CMakeFiles/Makefile2:296: recipe for target 'lua-5.3.5/CMakeFiles/lua-5.3.5-interpreter.dir/all' failed
make[1]: *** [lua-5.3.5/CMakeFiles/lua-5.3.5-interpreter.dir/all] Error 2
[ 98%] Linking C executable /home/ron/fips-workplace/fips-deploy/fips-lua/linux-make-debug/lua-5.1.4-compiler
[100%] Linking C executable /home/ron/fips-workplace/fips-deploy/fips-lua/linux-make-debug/lua-5.1.4-interpreter
liblua-5.1.4-lib.a(loslib.c.o): In function `os_tmpname':
/home/ron/fips-workplace/fips-lua/lua-5.1.4/src/loslib.c:60: warning: the use of `tmpnam' is dangerous, better use `mkstemp'
liblua-5.1.4-lib.a(lmathlib.c.o): In function `math_sin':
/home/ron/fips-workplace/fips-lua/lua-5.1.4/src/lmathlib.c:32: undefined reference to `sin'
liblua-5.1.4-lib.a(lmathlib.c.o): In function `math_sinh':
/home/ron/fips-workplace/fips-lua/lua-5.1.4/src/lmathlib.c:37: undefined reference to `sinh'
liblua-5.1.4-lib.a(lmathlib.c.o): In function `math_cos':
/home/ron/fips-workplace/fips-lua/lua-5.1.4/src/lmathlib.c:42: undefined reference to `cos'
liblua-5.1.4-lib.a(lmathlib.c.o): In function `math_cosh':
/home/ron/fips-workplace/fips-lua/lua-5.1.4/src/lmathlib.c:47: undefined reference to `cosh'
liblua-5.1.4-lib.a(lmathlib.c.o): In function `math_tan':
/home/ron/fips-workplace/fips-lua/lua-5.1.4/src/lmathlib.c:52: undefined reference to `tan'
liblua-5.1.4-lib.a(lmathlib.c.o): In function `math_tanh':
/home/ron/fips-workplace/fips-lua/lua-5.1.4/src/lmathlib.c:57: undefined reference to `tanh'
liblua-5.1.4-lib.a(lmathlib.c.o): In function `math_asin':
/home/ron/fips-workplace/fips-lua/lua-5.1.4/src/lmathlib.c:62: undefined reference to `asin'
liblua-5.1.4-lib.a(lmathlib.c.o): In function `math_acos':
/home/ron/fips-workplace/fips-lua/lua-5.1.4/src/lmathlib.c:67: undefined reference to `acos'
liblua-5.1.4-lib.a(lmathlib.c.o): In function `math_atan':
/home/ron/fips-workplace/fips-lua/lua-5.1.4/src/lmathlib.c:72: undefined reference to `atan'
liblua-5.1.4-lib.a(lmathlib.c.o): In function `math_atan2':
/home/ron/fips-workplace/fips-lua/lua-5.1.4/src/lmathlib.c:77: undefined reference to `atan2'
liblua-5.1.4-lib.a(lmathlib.c.o): In function `math_ceil':
/home/ron/fips-workplace/fips-lua/lua-5.1.4/src/lmathlib.c:82: undefined reference to `ceil'
liblua-5.1.4-lib.a(lmathlib.c.o): In function `math_floor':
/home/ron/fips-workplace/fips-lua/lua-5.1.4/src/lmathlib.c:87: undefined reference to `floor'
liblua-5.1.4-lib.a(lmathlib.c.o): In function `math_fmod':
/home/ron/fips-workplace/fips-lua/lua-5.1.4/src/lmathlib.c:92: undefined reference to `fmod'
liblua-5.1.4-lib.a(lmathlib.c.o): In function `math_sqrt':
/home/ron/fips-workplace/fips-lua/lua-5.1.4/src/lmathlib.c:105: undefined reference to `sqrt'
liblua-5.1.4-lib.a(lmathlib.c.o): In function `math_pow':
/home/ron/fips-workplace/fips-lua/lua-5.1.4/src/lmathlib.c:110: undefined reference to `pow'
liblua-5.1.4-lib.a(lmathlib.c.o): In function `math_log':
/home/ron/fips-workplace/fips-lua/lua-5.1.4/src/lmathlib.c:115: undefined reference to `log'
liblua-5.1.4-liblua-5.1.4-lib.a(lvm.c.o): In function `Arith':
/home/ron/fips-workplace/fips-lua/lua-5.1.4/src/lvm.c:333: undefined reference to `floor'
/home/ron/fips-workplace/fips-lua/lua-5.1.4/src/lvm.c:334: undefined reference to `pow'
liblua-5.1.4-lib.a(lvm.c.o): In function `luaV_execute':
/home/ron/fips-workplace/fips-lua/lua-5.1.4/src/lvm.c:495: undefined reference to `floor'
/home/ron/fips-workplace/fips-lua/lua-5.1.4/src/lvm.c:499: undefined reference to `pow'
liblua-5.1.4-lib.a(lcode.c.o): In function `constfolding':
/home/ron/fips-workplace/fips-lua/lua-5.1.4/src/lcode.c:711: undefined reference to `floor'
/home/ron/fips-workplace/fips-lua/lua-5.1.4/src/lcode.c:712: undefined reference to `pow'
lib.acollect2: error: ld returned 1 exit status
(lmathlib.c.o): In function `math_log10':
/home/ron/fips-workplace/fips-lua/lua-5.1.4/src/lmathlib.c:120: undefined reference to `log10'
liblua-5.1.4-lib.a(lmathlib.c.o): In function `math_exp':
/home/ron/fips-workplace/fips-lua/lua-5.1.4/src/lmathlib.c:125: undefined reference to `exp'lua-5.1.4/CMakeFiles/lua-5.1.4-compiler.dir/build.make:95: recipe for target '/home/ron/fips-workplace/fips-deploy/fips-lua/linux-make-debug/lua-5.1.4-compiler' failed
make[2]: *** [/home/ron/fips-workplace/fips-deploy/fips-lua/linux-make-debug/lua-5.1.4-compiler] Error 1
CMakeFiles/Makefile2:89: recipe for target 'lua-5.1.4/CMakeFiles/lua-5.1.4-compiler.dir/all' failed
make[1]: *** [lua-5.1.4/CMakeFiles/lua-5.1.4-compiler.dir/all] Error 2

liblua-5.1.4-lib.a(lmathlib.c.o): In function `math_random':
/home/ron/fips-workplace/fips-lua/lua-5.1.4/src/lmathlib.c:193: undefined reference to `floor'
/home/ron/fips-workplace/fips-lua/lua-5.1.4/src/lmathlib.c:200: undefined reference to `floor'
liblua-5.1.4-lib.a(lvm.c.o): In function `Arith':
/home/ron/fips-workplace/fips-lua/lua-5.1.4/src/lvm.c:333: undefined reference to `floor'
/home/ron/fips-workplace/fips-lua/lua-5.1.4/src/lvm.c:334: undefined reference to `pow'
liblua-5.1.4-lib.a(lvm.c.o): In function `luaV_execute':
/home/ron/fips-workplace/fips-lua/lua-5.1.4/src/lvm.c:495: undefined reference to `floor'
/home/ron/fips-workplace/fips-lua/lua-5.1.4/src/lvm.c:499: undefined reference to `pow'
liblua-5.1.4-lib.a(lcode.c.o): In function `constfolding':
/home/ron/fips-workplace/fips-lua/lua-5.1.4/src/lcode.c:711: undefined reference to `floor'
/home/ron/fips-workplace/fips-lua/lua-5.1.4/src/lcode.c:712: undefined reference to `pow'
...
```

从一片'undefined reference to'的报错看出，未定义的符号引用都是来自math数学库的函数，这个数学库是C标准库的一部分。报错的相关文件中都有#include <math.h>的引用，也就是说函数是有声明的，问题出在链接时库文件（math.a）找不到。

## 简单处理

在CMakeLists.txt中将fips_deps修改成

```
fips_deps(lua-5.1.4-lib m)
```

编译时会增加-lm的选项来链接math库。但是我又不想每个平台都这么做，于是改成

```
if(UNIX)
fips_deps(m)
endif()
```

当然作为号称跨平台的IBE，在配置文件中不应该出现这些platform的分值判断才对，所以我写了个简单的例子看看普通的编译是不是也找不到math.a。

```c
// test.c
#include <stdio.h>
#include <math.h>
int main(int argc, char *argv[]) {
    printf("%0.2f\n", sin(30));
    return 0;
}
```

然后编译，可以直接通过。

```
gcc test.c -o test
```

这表示普通的编译是可以找到math.a的，问题就出在：为啥fips的linux.cmake中定义的编译选项排除了math.a的链接，非得通过fips_deps(m)的方式手动增加-lm的链接。查看linux.cmake找到对于time标准库的处理。

```
check_library_exists(rt clock_gettime "time.h" FOUND_CLOCK_GETTIME)
if (FOUND_CLOCK_GETTIME)
    set(CMAKE_EXE_LINKER_FLAGS "${CMAKE_EXE_LINKER_FLAGS} -lrt")
endif()
```

模仿之写了一个

```
check_library_exists(m sin "math.h" FOUND_MATH_SIN)
if (FOUND_MATH_SIN)
    set(CMAKE_EXE_LINKER_FLAGS "${CMAKE_EXE_LINKER_FLAGS} -lm")
endif()
```

重新build，没有效果。发了 [issue](https://github.com/floooh/fips/issues/247) 给作者，目前只能暂时用if(UNIX)来做了。

## 其他人的处理

这里有两个开源项目做了类似的工作，值得参考。

[原作者的](https://github.com/floooh/fips-lua)

这里只是把lua编译成lib，没有走到链接这一步，所以没啥参考性。

[原作者好基友的的](https://github.com/mgerhardy/fips-lua)

注意这段

```
# Setup needed variables and libraries
if (LUA_USE_POSIX)
    # On POSIX Lua links to standard math library "m"
    list(APPEND LIBS m)
endif()
```

我觉得是破案了，为了linux平台的编译，需要用cmake添加编译参数。