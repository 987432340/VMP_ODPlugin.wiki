# 优化栈

根据当前新加入UD的指令，分3类进行优化
1. POP
2. RETN
3. 其他指令的优化

POP

- 找POP之前Push进数据的指令，退出优化，有[log实例](https://github.com/987432340/VMP_ODPlugin/wiki/%E6%A0%88%E4%BC%98%E5%8C%96---POP%E4%BC%98%E5%8C%96%E8%A7%84%E5%88%991)
![图片](http://7xn4yz.com1.z0.glb.clouddn.com/pop1.png)
- 找POP之前pop的数据，并且定义了的数据位置小于当前esp，继续优化（这一部分的实例没找到）
- esp位置大于等于当前ESP位置，退出优化（见第三种情况）

RETN

- 向前找到往栈里push数据并且esp小于当前esp位置的指令，第一次不优化，剩下的全部优化掉（感觉和pop的第一种情况一样，因为retn相当于pop+jmp，所以第一个pop的数值是有用的，但是后面再pop就等同于垃圾指令了）
- 向前找到从栈上pop数据并且在栈上定义数据的位置比当前esp位置小的指令，全部优化掉（这一部分的实例没找到）
- esp位置大于等于当前ESP位置，退出优化（见第三种情况）

其他指令

- 往栈里push数据并且esp小于当前esp位置的指令，全部优化掉

```asm
/*
    规则如下：tmp->preNode->stackDef<0 && tmp->preNode->espPos < _esp_pos
    即某一前向节点向栈里压入了数据(push)，且esp位置比当前位置要小
    为什么esp位置比当前位置小呢？因为当前节点的指令使栈上数据弹出了（pop）
    
    实例分析：当有这样的汇编指令序列时，当前节点是0040C4CD，向前优化
    首先，前一条指令0040C4C6，Sk:[0]，没有push/pop动作，跳过
    再向前找到0040C4C1，这条指令的esppos(-44)<espPos(-8)，相当于之前push过的4字节数据没啥用了
    再向前找到0040C4C0，这条指令的esppos(-40)<espPos(-8)，相当于之前push过的32字节数据没啥用了
*/
0040C4C0   pushad                                    espPos:[-40], Sk:[-32], EspDef:[-40], EspRef:[0], EspRRef:[0]
0040C4C1   push    F174BBD1                          espPos:[-44], Sk:[-4], EspDef:[-44], EspRef:[0], EspRRef:[0]
0040C4C6   mov     dword ptr [esp], 6843BB09         espPos:[-44], Sk:[0], EspDef:[-44], EspRef:[0], EspRRef:[0]
0040C4CD   lea     esp, dword ptr [esp+24]           espPos:[-08], Sk:[36], EspDef:[0], EspRef:[0], EspRRef:[-8]
0
```

这里有个小问题的猜想，这里push，pop的数字刚好吻合，pop了36，向前优化了32+4没什么问题，假如不是这么巧合，向前优化的字节多了，不就炸了么？应该加上对stackdef的验证，万一优化多了就不好了。

所以这里算是验证吧，直接break，并且优化掉当前节点，正负相抵了
```cpp
				else if (tmp->preNode->espPos>=_esp_pos)
				{
					_tail->isDiscarded = true;
					break;
				}
```
实例2
```cpp
00409A65   pushad              (10)                  espPos:[-0000040], Sk:[-32], EspDef:[-40], EspRef:[0], EspRRef:[0]
00409A66   jmp     00409BF4                          espPos:[-0000040], Sk:[0], EspDef:[0], EspRef:[0], EspRRef:[0]
00409BF4   call    00409998    (9)                   espPos:[-0000044], Sk:[-4], EspDef:[-44], EspRef:[0], EspRRef:[0]
00409998   pushfd              (8)                   espPos:[-0000048], Sk:[-4], EspDef:[-48], EspRef:[0], EspRRef:[0]
00409999   mov     dword ptr [esp+24], ecx           espPos:[-0000048], Sk:[0], EspDef:[-12], EspRef:[0], EspRRef:[0]
0040999D   mov     word ptr [esp], di                espPos:[-0000048], Sk:[0], EspDef:[-48], EspRef:[0], EspRRef:[0]
004099A1   pushad              (7)                   espPos:[-0000080], Sk:[-32], EspDef:[-80], EspRef:[0], EspRRef:[0]
004099A2   call    00409100    (6)                   espPos:[-0000084], Sk:[-4], EspDef:[-84], EspRef:[0], EspRRef:[0]
00409100   mov     dword ptr [esp+44], ebp           espPos:[-0000084], Sk:[0], EspDef:[-16], EspRef:[0], EspRRef:[0]
00409104   push    dword ptr [esp+4]  (5)            espPos:[-0000088], Sk:[-4], EspDef:[-88], EspRef:[-80], EspRRef:[0]
00409108   pushfd  (4)                               espPos:[-0000092], Sk:[-4], EspDef:[-92], EspRef:[0], EspRRef:[0]
00409109   mov     dword ptr [esp+48], esi           espPos:[-0000092], Sk:[0], EspDef:[-20], EspRef:[0], EspRRef:[0]
0040910D   call    00401326  (3)                     espPos:[-0000096], Sk:[-4], EspDef:[-96], EspRef:[0], EspRRef:[0]
00401326   mov     byte ptr [esp+4], ah              espPos:[-0000096], Sk:[0], EspDef:[-92], EspRef:[0], EspRRef:[0]
0040132A   pushfd  (2)                               espPos:[-0000100], Sk:[-4], EspDef:[-100], EspRef:[0], EspRRef:[0]
0040132B   mov     byte ptr [esp+4], 0E8             espPos:[-0000100], Sk:[0], EspDef:[-96], EspRef:[0], EspRRef:[0]
00401330   mov     dword ptr [esp+4C], edx           espPos:[-0000100], Sk:[0], EspDef:[-24], EspRef:[0], EspRRef:[0]
00401334   mov     byte ptr [esp+4], 0B7             espPos:[-0000100], Sk:[0], EspDef:[-96], EspRef:[0], EspRRef:[0]
00401339   mov     dword ptr [esp+48], edi           espPos:[-0000100], Sk:[0], EspDef:[-28], EspRef:[0], EspRRef:[0]
0040133D   call    004013D6  (1)                     espPos:[-0000104], Sk:[-4], EspDef:[-104], EspRef:[0], EspRRef:[0]
004013D6   mov     dword ptr [esp+48], edi           espPos:[-0000104], Sk:[0], EspDef:[-32], EspRef:[0], EspRRef:[0]
004013DA   lea     esp, dword ptr [esp+48]           espPos:[-0000032], Sk:[72], EspDef:[0], EspRef:[0], EspRRef:[-32]

```

- 从栈上pop数据并且在栈上定义数据的位置比当前esp位置小的指令，全部优化掉（这一部分的实例没找到）
- 找到esp位置大于或等于当前指令，则优化当前添加的这条指令，正是上面的验证退出部分。

### 总结

这3种优化方式的具体实现都大同小异，感觉基本雷同，唯一缺少实例去理解每一种的第二种情况的优化策略。

# 优化UD链


**第1种**：优化掉无堆栈操作且无寄存器定义的指令，例如：

```
jmp、JCC指令
prefix rep:前缀指令
```

**第2种**：优化掉给同一寄存器连续赋值的指令

```asm
;Ref:dx,Def:si
00409178   xchg    si, dx                             Def:[00000000], Ref:[00000300], Sk:[0], EspDef:[0], EspRef:[0], EspRRef:[0]
0040A666   pop     dword ptr [esp]                    Def:[00030000], Ref:[00030000], Sk:[0], EspDef:[-40], EspRef:[-44], EspRRef:[0]
;Ref:eax,Def:esi
0040A669   lea     esi, dword ptr [eax+A65F4F21]      Def:[03000000], Ref:[00000007], Sk:[0], EspDef:[0], EspRef:[0], EspRRef:[0]
所以优化掉00409178处的指令
```
