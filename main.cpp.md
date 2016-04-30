# 结构

```cpp
/*
 *	主要是这4个函数来执行具体的功能代码
 *	而其他都是OD的界面实现的代码
 */

void AnalyseVMP(void *item);
void PatchHashVMP();
void ToOEPVMP();
void FixAPIVMP();
```
# AnalyseVMP

对全局的curVmpExplore进行判断

1. 首次进入分析时，调用VmpExplore::AnalyseVMP函数
2. curVmpExplore对象的起始地址等于开始地址时，打印VMP信息
3. curVmpExplore对象的起始地址不等于开始地址时，新new VmpExplore对象，分析VMP