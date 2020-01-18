# Lua Opcode 混淆踩坑记

## 目标

1. Opcode 相关静态数据乱序
2. 创建10%的自定义无效OPCODE（OP_NOP_X）
3. 向字节码文件插入10%自定义无效OPCODE

## 实现方式

1. python脚本实现

相关文件包括 lopcodes.h lopcodes.c。一共有 enum name mode 三个数据结构（列表）。

2. python脚本实现

同上

3. 修改源码 DumpCode 接口

复制 f->code 生成更长的 Instruction 数组，向其中插入无效 OPCODE。

## 难题

1. 相对偏移地址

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

1. 相对偏移地址

* LoadCode 还原 f->code

这恐怕是最简单的实现方式。

因为 DumpCode 插入了无效 OPCODE，那我们在逆向逻辑中去掉这些 OPCODE 就能保证 iAsBx 的相对偏移地址是正确的。

* 有向图手动调整 sBx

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

最后让 SETARG_sBx(*(i.code), i.to->pos - i.pos); 修正 sBx 的值。

* 不破坏 iAsBx 的插入无效 OPCODE 的方法

自定义内容：

1. 脚本关键字 nop
2. 虚拟机对 nop 的解析 —— OP_NOP_X

在遍历 lua 文件时，对 script 文本文件插入一定量的 nop，然后再交给 interpreter/compiler 执行。
