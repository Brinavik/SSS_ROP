# 2A 靶子来源与校验

## 结论

课程 PDF 没有附带靶子文件；6 道基础题来自 CTF-Wiki 的“基本 ROP”示例
（bamboofox 系列），靶子、源码和参考 exp 都在公开仓库
`ctf-wiki/ctf-challenges` 中：

- 仓库根目录：<https://github.com/ctf-wiki/ctf-challenges>
- 本实验对应目录：
  <https://github.com/ctf-wiki/ctf-challenges/tree/master/pwn/linux/user-mode/stackoverflow>
- 讲解中给出的文档：
  <https://ctf-wiki.org/pwn/linux/user-mode/stackoverflow/x86/basic-rop/>

## 文件映射

| 本地目录 | 远程目录（相对仓库根） | 关键文件 |
|---|---|---|
| `ret2text/` | `pwn/linux/user-mode/stackoverflow/ret2text/bamboofox-ret2text` | `ret2text`, `ret2text.c`, `exploit.py` |
| `ret2shellcode/` | `pwn/linux/user-mode/stackoverflow/ret2shellcode/ret2shellcode-example` | `ret2shellcode`, `ret2shellcode.c`, `exploit.py` |
| `ret2syscall/` | `pwn/linux/user-mode/stackoverflow/ret2syscall/bamboofox-ret2syscall` | `rop`, `rop.c`, `exploit.py` |
| `ret2libc1/` | `pwn/linux/user-mode/stackoverflow/ret2libc/ret2libc1` | `ret2libc1`, `ret2libc1.c`, `exploit.py` |
| `ret2libc2/` | `pwn/linux/user-mode/stackoverflow/ret2libc/ret2libc2` | `ret2libc2`, `ret2libc.c`, `exploit.py` |
| `ret2libc3/` | `pwn/linux/user-mode/stackoverflow/ret2libc/ret2libc3` | `ret2libc3`, `ret2libcGOT.c`, `libc.so`, `exploit.py` |

原始下载 URL 的通用形式：

```text
https://raw.githubusercontent.com/ctf-wiki/ctf-challenges/master/pwn/linux/user-mode/stackoverflow/<题目目录>/<文件名>
```

例如：

```text
https://raw.githubusercontent.com/ctf-wiki/ctf-challenges/master/pwn/linux/user-mode/stackoverflow/ret2text/bamboofox-ret2text/ret2text
```

## 校验记录

所有二进制均为 `ELF 32-bit LSB ... Intel 80386`，非 PIE，与本实验的 IA-32 环境一致。
`pwn checksec` 的关键结果：

| 题目 | RELRO | Canary | NX | PIE |
|---|---|---|---|---|
| ret2text | Partial | No | Enabled | No (0x8048000) |
| ret2shellcode | Partial | No | Stack executable / RWX（见下） | No (0x8048000) |
| ret2syscall (`rop`) | Partial | No | Enabled | No (0x8048000) |
| ret2libc1 | Partial | No | Enabled | No (0x8048000) |
| ret2libc2 | Partial | No | Enabled | No (0x8048000) |
| ret2libc3 | Partial | No | Enabled | No (0x8048000) |

与讲解 PDF 中截图的关键地址一致：

- ret2text：`secure()` 内 `system("/bin/sh")` 参数处 `0x0804863a`；
- ret2libc1：`system@plt = 0x08048460`，`/bin/sh = 0x08048720`；
- ret2libc2：`gets@plt = 0x08048460`，`system@plt = 0x08048490`，`buf2 = 0x0804a080`；
- ret2shellcode：`buf2 = 0x0804a080`；
- ret2syscall：`pop eax; ret = 0x080bb196`，`pop edx; pop ecx; pop ebx; ret = 0x0806eb90`，
  `int 0x80 = 0x08049421`，`/bin/sh = 0x080be408`。

## 运行注意

1. `ret2shellcode` 在新内核上默认没有可写可执行段（CTF-Wiki 也注明应使用
   Ubuntu 18.04 或更老内核）。本机可用 `setarch` 恢复 `READ_IMPLIES_EXEC`：

   ```bash
   setarch i386 -X ./ret2shellcode
   ```

   已验证：不加 `setarch` 时进程在跳到 `buf2` 后崩溃；加 `setarch i386 -X` 后 bss 变为
   `rwxp`，exp 可正常拿到 shell。

2. `ret2libc3` 自带的 `libc.so` 是 Ubuntu GLIBC 2.23。若直接在当前 Ubuntu 22.04
   （glibc 2.35）上运行，泄露地址对应的是系统 32 位 libc，应使用
   `/lib/i386-linux-gnu/libc.so.6` 计算偏移；若要用题目自带 libc，需要配套的
   `ld-2.23.so` 或 `patchelf` 设置 loader，不能只 `LD_PRELOAD`。

3. 参考 `exploit.py` 多数是 Python 2 写法（`print`、字符串/bytes 混用），直接运行会报错；
   写自己的 exp 时按 Python 3 + pwntools 4.x 改写。
