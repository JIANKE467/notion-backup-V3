---
{
  "id": "43b5a2dd-8276-8000-bd32-c43947afa610",
  "url": "https://app.notion.com/p/4-1-3AT-T-intel-43b5a2dd82768000bd32c43947afa610",
  "created_time": "2026-12-19T07:43:00.000Z",
  "last_edited_time": "2026-12-19T07:47:00.000Z"
}
---

#  4.1.3AT&T格式和intel格式

# AT&T 格式
通常在Unix，Linux中使用
# intel格式
通常在Windows中使用
# 区别
了解即可，无需过多关注，我们默认使用的都是intel格式
|  | **AT&T 格式** | **Intel 格式** |
| --- | --- | --- |
| **目的操作数d、源操作数s** | `op s, d`
注：源操作数在左，目的操作数在右 | `op d, s`
注：源操作数在右，目的操作数在左 |
| **寄存器的表示** | `mov %ebx, %eax`
注：寄存器名之前必须加"%" | `mov eax, ebx`
注：直接写寄存器名即可 |
| **立即数的表示** | `mov $985, %eax`
注：立即数之前必须加"$" | `mov eax, 985`
注：直接写数字即可 |
| **主存地址的表示** | `mov %eax, (af996h)`
注：用“小括号” | `mov [af996h], eax`
注：用“中括号” |
| **读写长度的表示** | `movb $5, (af996h)`
`movw $5, (af996h)`
`movl $5, (af996h)`
`addb $4, (af996h)`
注：指令后加 b、w、l 分别表示读写长度为byte、word、dword | `mov byte ptr [af996h], 5`
`mov word ptr [af996h], 5`
`mov dword ptr [af996h], 5`
`add byte ptr [af996h], 4`
注：在主存地址前说明读写长度byte、word、dword |
| **主存地址偏移量的表示** | `movl -8(%ebx), %eax`
注：*偏移量*(基础)

`movl 4(%ebx, %ecx, 32), %eax`
注：*偏移量*(基础, 变址, 比例因子) | `mov eax, [ebx - 8]`
注：[基址+偏移量]

`mov eax, [ebx + ecx*32 + 4]`
注：[基址+变址*比例因子+偏移量] |
