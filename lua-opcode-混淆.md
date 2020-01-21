# lua opcode 混淆

## 目标

```
1. 新增【无用的 opcode / nop】

	1.1. nop 数量 = 17
		opcode 6位表示，lua 5.3.5有47个opcode，2^6-47 = 17

	1.2. nop 隐蔽性
		nop 要足够像 opcode 才行，这样混入时不易被识别出来
		参数 A B C 的数值分布

2. 按比例插入 nop / 代码混淆 / obfuscate

	2.1 比例控制/档位
		f->code 数组长度 f->pc
		为了简化运算，提高效率，尽量使用位运算计算比例 【 f->pc>>n 】，n 值与比例关系如下：
		1----------50%
		2----------25%
		3----------12.5%
		4----------6.25%
		5----------3.125%
		前3个档位就够用了。		

	2.2. dump【字节码文件/bytecode】时的代码混淆 / DumpCode
		* 对proto，生成新的 f->code 数组
			该函数需封装，复用于 2. 和 3.
		* 相对偏移地址的处理（ iAsBx 指令 ）
			OP_JMP/OP_FORLOOP/OP_FORPREP/OP_TFORLOOP

	2.3. 【语法解析 / parser】 时的代码混淆 / luaL_loadfile
		close_func 时 proto 已成型，此时做混淆
		* 内存访问越界的BUG
			合并（链表/nop+数组/opcode）算法

	2.4. bytecode 加载时的代码混淆 / LoadCode
		也可以实现一个反向工具（去nop）用于调试

3. 乱序 opcode
	
	3.1 相关变量/文件：
	* luaP_opnames/lopcodes.c
	* luaP_opmodes/lopcodes.c
	* OpCode/lopcodes.h
	
4. 加密字符串/性能..

	4.1. 花指令
		* 看似有用的操作码，但是程序计数器执行不到
		* 参考 C/汇编 代码混淆方案

	4.2. 【方案A】 位运算异或 + key生成（上下文+类机制）
		key生成以保证每个字符串加密都是独立的

	4.3. 【方案B】 openssl API
		evp.h 加密库（AES/IDEA/RC4/BLOWFISH...）
		确切地说，这是个武器库...用起来后，工作主要内容在于对于武器威力的测试了：
		Unit Test——不同算法的性能对比

	4.4. string.dump 的处理
		防破解

5. luac的格式【bytecode】
	
	5.1. 文件头格式
```

## 实现方式

1. python脚本实现

相关文件包括 lopcodes.h lopcodes.c。一共有 enum name mode 三个数据结构（列表）。

2. python脚本实现

同上

3. 修改源码 DumpCode 接口

复制 f->code 生成更长的 Instruction 数组，向其中插入无效 OPCODE。

## 难题

### 1. 相对偏移地址

问题出在插入无效数组后，对某些涉及到相对偏移地址跳转的指令产生影响，典型例子：OP_JMP。

![左：插入前。右：插入后，导致JMP没有跳转到正确的指令地址上](https://raw.githubusercontent.com/Ron2014/fips-lua/master/images/Snipaste_2020-01-17_21-28-38.png)

这类指令主要有4个

```c
OP_JMP,/*	A sBx	pc+=sBx; if (A) close all upvalues >= R(A - 1)	*/
OP_FORLOOP,/*	A sBx	R(A)+=R(A+2); if R(A) <?= R(A+1) then { pc+=sBx; R(A+3)=R(A) }*/
OP_FORPREP,/*	A sBx	R(A)-=R(A+2); pc+=sBx				*/
OP_TFORLOOP,/*	A sBx	if R(A+1) ~= nil then { R(A)=R(A+1); pc += sBx   }*/
```

![参见 lopcodes.h 中的 enum](https://raw.githubusercontent.com/Ron2014/fips-lua/master/images/Snipaste_2020-01-18_09-31-39.png)

全部都是 iAsBx 类型，全部都有 pc += sBx 逻辑。而且 s 是 signed 的意思，即 sBx 可能为负数。跳转逻辑可能往前，也肯能往后。

## 解决方案

### 1. 相对偏移地址

#### LoadCode 还原 f->code

因为 DumpCode 插入了无效 OPCODE，那我们在逆向逻辑中去掉这些 OPCODE 就能保证 iAsBx 的相对偏移地址是正确的。

* 评价

这恐怕是最简单的实现方式，**也是最不安全的方式！**

严格来说，这个做法仅对文件做了代码混淆，内存是没有混淆的。

**对于可以 查看/dump内存数据、设置断点 等调试/逆向工具来说，这种做法没有任何防范措施。**

所以，我们的目标是：**在内存中依然要保存混淆代码！** 去尝试其他方法吧~

#### 有向图手动调整 sBx

这个方法涉及数据结构、算法，比较秀。

在 DumpCode 时，可以对 f->code 中的 iAsBx 指令建立有向图，把简单的 pc += sBx 【程序计数器偏移关系】变成 node-to-node 【指令到指令关系】。

```c
typedef struct node{
    int pos;  // 指令 code 在 f->code 中的索引
    Instruction *code;  // 指令内容
    struct node *to;  // 如果是 iAsBx 指令，它将跳转到的指令
} node;
```

在插入无效 OPCODE 的同时，调整指令在新的指令数组 f->code 中的索引 pos。

最后让 SETARG_sBx(*(i.code), i.to->pos - i.pos - 1); 修正 sBx 的值。

* 评价

这个方法能保证在不修改 LoadCode 的情况下，加载到内存中的代码依然是混淆状态，并且可以正确执行。

只要能保证 **程序计数器跳转 pc+=sBx 后的指令依然还在 f->code 数组中**，那么这种处理方式就成立！

所以需要排查一下，lua 虚拟机中的 iAsBx 指令是否支持跨 Proto 的指令跳转 （**如果实现了，那也是神了吧，那还算是相对偏移地址么？**）

有一点要注意的是，该方法承接 DumpCode 的思路，只有在 dump 字节码文件时才触发代码混淆。

也就是说，直接加载 lua 文本文件，生成的 Proto 是未混淆的。

此时，破解者可以通过 【加载 lua 文本文件的内存数据】和【dump 字节码文件后再加载的内存数据】做对比，猜出 opcode 的乱序和混淆规则。

所以保险起见，对于外放程序（Release版），应该屏蔽掉直接加载 lua 文本文件的功能。

PS. lua 虚拟机执行实际上分两种模式：

1. lua 文本文件
2. lua （混淆后的）字节码文件

其次，如果字节码文件没有混淆，那么读入到内存后也没有混淆（LoadCode没做任何事）。此时查看/修改内存、设置断点等调试/逆向工具又可以派上用场了。如此看来，需要做代码混淆的逻辑应该包括三部分：

1. DumpCode
2. LoadFile（文本文件）
3. LoadCode（字节码文件）

如上所说，lua 虚拟机只有两种执行模式，所以**只要 LoadFile & LoadCode 全都做了代码混淆，DumpCode 不做任何处理也没什么关系了！**

所以我们未来的工作，应该是把精力放在这两部分：

1. LoadFile
2. LoadCode

#### 不破坏 iAsBx 的插入无效 OPCODE 的方法

##### 直接从脚本的文本文件插入无效 OPCODE

自定义内容：

1. 脚本关键字 nop
2. 虚拟机对 nop 的解析 —— OP_NOP_X

在遍历 lua 文件时，对 script 文本文件插入一定量的 nop，然后再交给 interpreter/compiler 执行。

##### 修改 lua 语法解析规则

因为需求是【按比例添加无效 OPCODE】，需要对 lua 递归下降分析法的语法树结构有一定认识，找准需要修改的混淆注入入口。

lua 语法分析实际上是 【文件 -> 字符串 -> OPCODE】的过程，严格来讲是 Proto 以及相关数据结构。

* 评价

该功能实现后，lua 虚拟机加载文本文件之后，也能在内存中处于混淆状态。

**与修改 DumpCode 的方法相辅相成。**

## Fake opcode 生成方法

首先从 OpCode 枚举定义来看，iABC 格式的指令是最多的，所以我们的 OP_NOP_X 也要定义成这个格式。

```c
LUAI_DDEF const lu_byte luaP_opmodes[NUM_OPCODES] = {
/*       T  A    B       C     mode		   opcode	*/
 opmode(0, 1, OpArgR, OpArgN, iABC),		/* OP_MOVE */
 opmode(0, 1, OpArgK, OpArgN, iABx),		/* OP_LOADK */
 opmode(0, 1, OpArgN, OpArgN, iABx),		/* OP_LOADKX */
 opmode(0, 1, OpArgU, OpArgU, iABC),		/* OP_LOADBOOL */
 opmode(0, 1, OpArgU, OpArgN, iABC),		/* OP_LOADNIL */
 opmode(0, 1, OpArgU, OpArgN, iABC),		/* OP_GETUPVAL */
 opmode(0, 1, OpArgU, OpArgK, iABC),		/* OP_GETTABUP */
 opmode(0, 1, OpArgR, OpArgK, iABC),		/* OP_GETTABLE */
 opmode(0, 0, OpArgK, OpArgK, iABC),		/* OP_SETTABUP */
 opmode(0, 0, OpArgU, OpArgN, iABC),		/* OP_SETUPVAL */
 opmode(0, 0, OpArgK, OpArgK, iABC),		/* OP_SETTABLE */
 opmode(0, 1, OpArgU, OpArgU, iABC),		/* OP_NEWTABLE */
 opmode(0, 1, OpArgR, OpArgK, iABC),		/* OP_SELF */
 opmode(0, 1, OpArgK, OpArgK, iABC),		/* OP_ADD */
 opmode(0, 1, OpArgK, OpArgK, iABC),		/* OP_SUB */
 opmode(0, 1, OpArgK, OpArgK, iABC),		/* OP_MUL */
 opmode(0, 1, OpArgK, OpArgK, iABC),		/* OP_MOD */
 opmode(0, 1, OpArgK, OpArgK, iABC),		/* OP_POW */
 opmode(0, 1, OpArgK, OpArgK, iABC),		/* OP_DIV */
 opmode(0, 1, OpArgK, OpArgK, iABC),		/* OP_IDIV */
 opmode(0, 1, OpArgK, OpArgK, iABC),		/* OP_BAND */
 opmode(0, 1, OpArgK, OpArgK, iABC),		/* OP_BOR */
 opmode(0, 1, OpArgK, OpArgK, iABC),		/* OP_BXOR */
 opmode(0, 1, OpArgK, OpArgK, iABC),		/* OP_SHL */
 opmode(0, 1, OpArgK, OpArgK, iABC),		/* OP_SHR */
 opmode(0, 1, OpArgR, OpArgN, iABC),		/* OP_UNM */
 opmode(0, 1, OpArgR, OpArgN, iABC),		/* OP_BNOT */
 opmode(0, 1, OpArgR, OpArgN, iABC),		/* OP_NOT */
 opmode(0, 1, OpArgR, OpArgN, iABC),		/* OP_LEN */
 opmode(0, 1, OpArgR, OpArgR, iABC),		/* OP_CONCAT */
 opmode(0, 0, OpArgR, OpArgN, iAsBx),		/* OP_JMP */
 opmode(1, 0, OpArgK, OpArgK, iABC),		/* OP_EQ */
 opmode(1, 0, OpArgK, OpArgK, iABC),		/* OP_LT */
 opmode(1, 0, OpArgK, OpArgK, iABC),		/* OP_LE */
 opmode(1, 0, OpArgN, OpArgU, iABC),		/* OP_TEST */
 opmode(1, 1, OpArgR, OpArgU, iABC),		/* OP_TESTSET */
 opmode(0, 1, OpArgU, OpArgU, iABC),		/* OP_CALL */
 opmode(0, 1, OpArgU, OpArgU, iABC),		/* OP_TAILCALL */
 opmode(0, 0, OpArgU, OpArgN, iABC),		/* OP_RETURN */
 opmode(0, 1, OpArgR, OpArgN, iAsBx),		/* OP_FORLOOP */
 opmode(0, 1, OpArgR, OpArgN, iAsBx),		/* OP_FORPREP */
 opmode(0, 0, OpArgN, OpArgU, iABC),		/* OP_TFORCALL */
 opmode(0, 1, OpArgR, OpArgN, iAsBx),		/* OP_TFORLOOP */
 opmode(0, 0, OpArgU, OpArgU, iABC),		/* OP_SETLIST */
 opmode(0, 1, OpArgU, OpArgN, iABx),		/* OP_CLOSURE */
 opmode(0, 1, OpArgU, OpArgN, iABC),		/* OP_VARARG */
 opmode(0, 0, OpArgU, OpArgU, iAx),			/* OP_EXTRAARG */
};
```

接下来就是参数 A B C 的设置了，为了确定其随机范围，我们需要对 lua 字节码文件做个统计，指令如下

```bash
$ ./lua-compiler -o output <input>
$ ./lua-compiler -l -l output | grep ARGS > log
$ cat log | awk '{print $2}' | awk -F':' '{print $2}' | sort -nr | uniq -c > loga
$ cat log | awk '{print $3}' | awk -F':' '{print $2}' | sort -nr | uniq -c > logb
$ cat log | awk '{print $4}' | awk -F':' '{print $2}' | sort -nr | uniq -c > logc
```

这样我们得到三个参数频率统计文件 loga logb logc，将他们贴入 Excel 绘制散点图

PS. 上面的 ARGS 是我特意加的，写在 luac.c 中

```c
static void PrintCode(const Proto* f)
{
 const Instruction* code=f->code;
 int pc,n=f->sizecode;
 for (pc=0; pc<n; pc++)
 {
  Instruction i=code[pc];
  OpCode o=GET_OPCODE(i);
  int a=GETARG_A(i);
  int b=GETARG_B(i);
  int c=GETARG_C(i);
  int ax=GETARG_Ax(i);
  int bx=GETARG_Bx(i);
  int sbx=GETARG_sBx(i);
  int line=getfuncline(f,pc);
  printf("ARGS\ta:%d\tb:%d\tc:%d",a,b,c);
  printf("\t%d\t",pc+1);
  ...
```

![左->右：argA/argB/argC的数值分布](https://raw.githubusercontent.com/Ron2014/fips-lua/master/images/Snipaste_2020-01-21_13-08-25.png)

根据图中信息，差不多能得到随机范围了

```c
    Instruction ret;
    ...
    // for more close to opcode
    // iABC is general
    int arg_A, arg_B, arg_C;
    arg_A = rand()%30;  // 0~29
    arg_A &= MAXARG_A;

    arg_B = rand()%20;  // 0~19
    if (rand()%9==0)    // 255~300
        arg_B = 255 + rand()%45;
    arg_B &= MAXARG_B;

    arg_C = rand()%25;  // 0~24
    if (rand()%6==0)    // 255~300
        arg_B = 255 + rand()%45;
    arg_C &= MAXARG_C;

    SETARG_A(ret, arg_A);
    SETARG_B(ret, arg_B);
    SETARG_C(ret, arg_C);
```