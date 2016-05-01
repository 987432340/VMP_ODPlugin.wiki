### AntiObscure文件总览
AntiObscure.cpp中有2个类：UD链（Inst_UD_Chain）和 UD节点 （Inst_UD_Node）。整个插件这2个类就是打通上层功能类和底层汇编指令的关键点，对汇编指令的读取，优化，都是在这个2个类上操作，所以说在学习这两个类时，会涉及处理vmp的基本思路，分析时要慢一点，学习作者的处理模型、基本思路，以便我们以后能在此基础上进行增改。


### UD链的入口函数

用于添加节点的AddNode函数有2个重载函数，一个调用另一个，把调用者记为AddNode1，把被调用者记为AddNode2。

UD链中的第一个被调用的函数就是**AddNode1**，完成这一函数后，就意味着向UD链添加一个节点成功。然而在这个函数中简单的调用了2个函数

- [x] 分析UD
- [ ] 添加UD节点2

##### 分析UD函数主要操作node

1. 新建UD节点并写节点的cmdInfo字段
2. 根据不同的指令，写node的其他字段

-----------------------------------------

## 第一部分写cmdInfo

主要的解释在代码的注释里，给出这段我自己加了注释的代码，以及[输出的log](https://github.com/987432340/VMP_ODPlugin/wiki/convertDisasm2Cmdinfo%E5%87%BD%E6%95%B0%E8%BE%93%E5%87%BAlog)
```cpp
/*
////////////////////cmd_info信息/////////////////////////////
	ulong ip;						///EIP
	int optType;//opcode type		///指令类型的枚举值
	op_info op[3];					///每个操作数信息
	ulong cmdLen;					///opcode长度
	char cmdBuf[MAXCMDSIZE];		///opcode
	char cmd[TEXTLEN];				///汇编指令文本
/////////////////////////////////////////////////////////////
	op_info.opType;	//操作数类型|操作数大小
	op_info.reg; 	//如果操作数是寄存器用了哪个寄存器
	op_info.opConst;//操作数常量值
*/
void convertDisasm2Cmdinfo(t_disasm* disasm, void* cmdbuf, ulong cmdlen, cmd_info* cmdinfo)
{
	cmdinfo->ip = disasm->ip;
	cmdinfo->cmdLen = cmdlen;
	memcpy(cmdinfo->cmdBuf, cmdbuf, cmdlen);
	strcpy(cmdinfo->cmd, disasm->result);
	cmdinfo->optType = GetOpcodeType(disasm->result);
	
	LOG(disasm->ip, LSFI("[+] 当前指令: %s", disasm->result), NULL, LOG_HILITE);
	
	for (int i = 0; i < 3; i++)
	{
		LOG(disasm->ip, LSFI("[+] : 第%d个操作数.opsize: %d",i,disasm->op[i].opsize), NULL, LOG_HILITE);
		if (!disasm->op[i].opsize)
			break;
		cmdinfo->op[i].reg = Regscale2Regtype(&disasm->op[i]);
		LOG(disasm->ip, LSFI("[+] : 第%d个操作数.reg: %x", i, cmdinfo->op[i].reg), NULL, LOG_HILITE);
		if (disasm->op[i].seg != 0xFF)
		{
			cmdinfo->op[i].opType |= OP_MEM;
			LOG(disasm->ip, LSFI("[+] : 第%d个操作数.opType: OP_MEM=4", i), NULL, LOG_HILITE);

		}
		else if (cmdinfo->op[i].reg)
		{
			cmdinfo->op[i].opType |= OP_REG;
			LOG(disasm->ip, LSFI("[+] : 第%d个操作数.opType: OP_REG=1", i), NULL, LOG_HILITE);

		}
		else
		{
			cmdinfo->op[i].opType |= OP_IMM;
			LOG(disasm->ip, LSFI("[+] : 第%d个操作数.opType: OP_MEM=2", i), NULL, LOG_HILITE);

		}

		cmdinfo->op[i].opType |= (OP_BYTE << (disasm->op[i].opsize/2));
		LOG(disasm->ip, LSFI("[+] : 第%d个操作数.opType: %x, or.num: %x", i, cmdinfo->op[i].opType, OP_BYTE << (disasm->op[i].opsize / 2)), NULL, LOG_HILITE);
		cmdinfo->op[i].opConst = disasm->op[i].opconst;
		LOG(disasm->ip, LSFI("[+] : 第%d个操作数.opconst: %x", i, disasm->op[i].opconst), NULL, LOG_HILITE);
	}
	LOG(0, LSFI(""), NULL, LOG_HILITE);
}
```
#### 总结一下各个字段

opType字段里包含2部分信息：

- 操作数大小
- 操作类型

  操作类型的全集只占最后的3个bit，OP_REG=0b1，OP_IMM=0b10，OP_MEM=0b100.

操作数在disasm结构中用字节做单位表示，DWORD操作数大小为4，WORD为2，byte为1。用编码的方式占用opType的高16位表示大小。



reg字段也是编码后的寄存器表示，比如esp=0x30000，具体的定义在AsmForm.h的reg_type中编码定义。



opconst字段一种形式是
```asm
    mov     dword ptr [esp], 0D80FC2F
```
这里的0D80FC2F，还有种形式是
```asm
    lea     esp, dword ptr [esp+24]
```
这里的24

----
## 第二部分

写node的其他字段并且根据传入的参数决定是否优化，优化的内容放入另一个页面解析



```cpp
	ulong opDef;//oprand def
	ulong opRef;//oprand ref
	int stackDef;//stack def
	
	int espPos;
	int espPosDef;
	int espPosRef;
	int espPosRRef;

	int ebpPosDef;
	int ebpPosRef;
```

#### part1

opDef、opRef的含义大致是，对于当前这条汇编指令，改变了哪个寄存器的值，把改变了的寄存器写在opDef里；对应的，引用了哪个寄存器的值，把引用了的寄存器写在opRef里。这种解释对于下面几条指令比较牵强。

```asm
;第一种是两个push，感觉好像没引用到esp，但是强行理解压入的数据往哪里压要看esp，所以也算Ref
[+] 当前指令: pushfd
Def:[00030000], Ref:[00030000]
[+] 当前指令: push    F174BBD1
Def:[00030000], Ref:[00030000]
;第二种是pushad，def里没出现esp说不过去
[+] 当前指令: pushad
Def:[00000000], Ref:[33337777]
```

#### part2



stackDef很容易理解，就是这条指令执行后栈的增减变化。



#### part3

 espPosDef、 espPosRef、espPosRRef这3个变量是用来说明这条指令执行后对栈上哪里的内存位置定义了数据，引用了数据，二次引用了数据。



