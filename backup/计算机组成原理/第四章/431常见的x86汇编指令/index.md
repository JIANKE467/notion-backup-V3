---
{
  "id": "43b5a2dd-8276-8051-ae46-c452e31c3b9d",
  "url": "https://app.notion.com/p/4-3-1-X86-43b5a2dd82768051ae46c452e31c3b9d",
  "created_time": "2026-12-19T07:33:00.000Z",
  "last_edited_time": "2026-12-19T07:43:00.000Z"
}
---

#  4.3.1常见的X86汇编指令

# 算数运算指令
| **功能** | **英文** | **汇编指令** | **注释** |
| --- | --- | --- | --- |
| 加 | add | `add d,s` | #计算 d+s，结果存入 d |
| 减 | subtract | `sub d,s` | #计算 d-s，结果存入 d |
| 乘 | multiply | `mul d,s` | #无符号数 d*s，乘积存入 d |
| 乘 | multiply | `imul d,s` | #有符号数 d*s，乘积存入 d |
| 除 | divide | `div s` | #无符号数除法 edx:eax/s，商存入 eax，余数存入 edx |
| 除 | divide | `idiv s` | #有符号数除法 edx:eax/s，商存入 eax，余数存入 edx |
| 取负数 | negative | `neg d` | #将 d 取负数，结果存入 d |
| 自增(++) | increase | `inc d` | #将 d++，结果存入 d |
| 自减(--) | decrease | `dec d` | #将 d--，结果存入 d |
**说明**：
- `destination`：目的地（`d` 目的操作数）
- `source`：来源地（`s` 源操作数）
- **目的操作数 d 不可以是常量**
# 逻辑运算指令
| **功能** | **英文** | **汇编指令** | **注释** |
| --- | --- | --- | --- |
| 与 | and | `and d,s` | #将 d、s 逐位相与，结果放回d |
| 或 | or | `or d,s` | #将 d、s 逐位相或，结果放回d |
| 非 | not | `not d` | #将 d 逐位取反，结果放回d |
| 异或 | exclusive or | `xor d,s` | #将 d、s 逐位异或，结果放回d |
| 左移 | shift left | `shl d,s` | #将d逻辑左移s位，结果放回d（通常s是常量） |
| 右移 | shift right | `shr d,s` | #将d逻辑右移s位，结果放回d（通常s是常量） |
