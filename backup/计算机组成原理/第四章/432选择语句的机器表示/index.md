---
{
  "id": "43b5a2dd-8276-801e-9dc4-d3fb646f0209",
  "url": "https://app.notion.com/p/4-3-2-43b5a2dd8276801e9dc4d3fb646f0209",
  "created_time": "2026-12-19T07:48:00.000Z",
  "last_edited_time": "2026-12-19T08:18:00.000Z"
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
