# 拔高题：HITCON CTF 2015 level5（ret2csu）

## 选题

来源：CTF-Wiki 中级 ROP 页面
<https://ctf-wiki.org/pwn/linux/user-mode/stackoverflow/x86/medium-rop/>

仓库目录：
<https://github.com/ctf-wiki/ctf-challenges/tree/master/pwn/linux/user-mode/stackoverflow/ret2__libc_csu_init/hitcon-level5>

选择理由：

- 题目自包含：二进制、C 源码、libc、参考 exp 都在同一目录；
- 技术点是 `__libc_csu_init` 的 ret2csu，适合写 4 页以上报告；
- 相比同页的 BROP（盲打远程服务，条件多、复现成本高），level5 更适合本地稳定复现。

## 文件

| 文件 | 说明 |
|---|---|
| `level5` | 64 位 ELF 靶子 |
| `level5.c` | 靶子源码 |
| `level5.py` | CTF-Wiki 参考 exp（仅参考，尚未运行） |
| `libc.so` / `libc.so.6` | 题目自带 libc（二者 SHA256 相同） |

原始下载 URL 通用形式：

```text
https://raw.githubusercontent.com/ctf-wiki/ctf-challenges/master/pwn/linux/user-mode/stackoverflow/ret2__libc_csu_init/hitcon-level5/<文件名>
```

## 校验

```text
level5: ELF 64-bit LSB executable, x86-64, dynamically linked, not stripped
```

`pwn checksec`：

```text
Arch:       amd64-64-little
RELRO:      Partial RELRO
Stack:      No canary found
NX:         NX enabled
PIE:        No PIE (0x400000)
```

源码关键点：

```c
void vulnerable_function() {
    char buf[128];
    read(STDIN_FILENO, buf, 512);
}
```

`read` 最多读 512 字节到 128 字节栈缓冲区，存在栈溢出。

题目自带 libc：

```text
GNU C Library (Ubuntu GLIBC 2.23-0ubuntu9)
```

当前系统是 glibc 2.35；后续做这题时，leak 和 libc 偏移必须配套，和 ret2libc3 的注意事项相同。

## SHA256

```text
16c4c3a872b2cf50dfead622fee7f2087fe5472882a8179dc67eda7b7c2e7ab6  level5
561a330fe5c1ac94b94c09d7ef577e7cbbcb1a294800962b7ff943451081e4fb  level5.c
4e935d0bfeb1613877384bbcb7a5b5b1967463ae5c6f283b258af99f8b351ba1  level5.py
4cd1a422a9aafcdcb1931ac8c47336384554727f57a02c59806053a4693f1c71  libc.so
4cd1a422a9aafcdcb1931ac8c47336384554727f57a02c59806053a4693f1c71  libc.so.6
```

## 状态

已完成 ret2csu 利用，exp 见 `2A/exploits/level5.py`，报告见 `2A/report/REPORT.md` 第 5 章。本机使用系统 64 位 libc（glibc 2.35）计算偏移；题目自带 `libc.so` 是 2.23，只有配对的 64 位 loader 才使用它的偏移。
