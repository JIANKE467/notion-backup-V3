---
{
  "id": "43b5a2dd-8276-801e-9dc4-d3fb646f0209",
  "url": "https://app.notion.com/p/4-3-2-43b5a2dd8276801e9dc4d3fb646f0209",
  "created_time": "2026-12-19T07:48:00.000Z",
  "last_edited_time": "2026-12-20T09:09:00.000Z"
}
---

#  4.3.2选择语句的机器表示

# 无条件转移指令JMP
JMP是无条件转移指令，机器读到这条指令后，会修改程序计数器PC，令其变为JMP指令指向的地址，等当前指令执行完毕，机器就会按照PC内存放的位置去寻址下一条指令
格式：
```assembly
jmp 地址码;
```
例：(运行到第3行时跳转至第5行）
```assembly
mov eax,7
mov ebx,6
jmp 5
mov ecx,ebx
mov ecx,eax
```
> 汇编中可以使用 “标号“  即  “字符”+“：”来锚定一个位置，今后如果被锚定的代码内存地址发生变化，标号仍可帮助使用者找到其位置
例：(运行到第3行时跳转至标号NEXT处）
```assembly
mov eax,7
mov ebx,6
jmp NEXT
mov ecx,ebx
NEXT:
mov ecx,eax
```
PS：无条件转移指令是无法实现分支效果的，因为它只会无脑跳转，不会判断
# 条件转移指令
有如下几种跳转指令
```assembly
je  <地址>    #jump when equal, 若a==b则跳转
jne <地址>    #jump when not equal, 若a!=b则跳转
jg  <地址>    #jump when greater than, 若a>b则跳转
jge <地址>    #jump when greater than or equal to, 若a>=b则跳转
jl  <地址>    #jump when less than, 若a<b则跳转
jle <地址>    #jump when less than or equal to, 若a<=b则跳转
```
> 这些跳转指令都是有条件跳转指令，不能单独使用，需要和比较指令cmp连用
例：
```assembly
    mov eax, [a]
    cmp eax, [b]     ; 比较 a 和 b
    jne  else_branch ; a != b 则跳到 else
    mov dword [x], 1 ; a == b，执行 x = 1
    jmp  end_if      ; 跳过 else 分支
else_branch:
    mov dword [x], 0
end_if:
```
# cmp比较指令
格式：
```assembly
cmp a,b #比较a和b两个数
```
原理：让ALU执行a-b减法运算
> cmp指令与条件转移指令连用时，转移指令通过检查ALU的OF，ZF，CF，SF标志位来确定条件是否成立
