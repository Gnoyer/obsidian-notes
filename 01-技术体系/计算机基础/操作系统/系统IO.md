---
title: "系统IO"
domain: 计算机基础
category: 操作系统
tags:
  - 计算机基础
  - CSAPP
status: refined
source: yuque
updated: 2026-12-15
book: CSAPP
---

# 系统I/O

> [!abstract] 10 秒速览
> 1. **一切皆文件**：Unix 将磁盘、终端、管道、网络套接字统一抽象为字节序列，通过**文件描述符（fd）**配合 `open`/`read`/`write`/`close`/`lseek` 操作。
> 2. **网络编程必须防不足值（Short Count）**：`read`/`write` 在信号中断或网络套接字上可能返回少于请求的字节数，应使用 **RIO** 循环封装或带缓冲读取。
> 3. **内核三级文件共享表**：**进程描述符表 → 系统文件表（存 offset 与引用计数）→ v-node 表（存元数据）**；这是理解 `open` 两次、`fork` 继承与 `dup2` 重定向的唯一钥匙。
> 4. **严禁混用 Stdio 与 Unix I/O**：Stdio 带有用户态缓冲（全缓冲/行缓冲/无缓冲），与直接操作内核缓冲的 Unix I/O 混用会导致偏移量不同步与数据错乱。

```mermaid
flowchart LR
    subgraph ProcA["进程 A 描述符表（私有）"]
        A1["fd 1 (stdout)"]
        A3["fd 3"]
    end

    subgraph ProcB["子进程 B 描述符表（fork 继承）"]
        B3["fd 3"]
    end

    subgraph FT["系统打开文件表（内核共享）"]
        FT1["文件表项 #1<br/>offset / refcnt = 2"]
        FT2["文件表项 #2<br/>独立 offset / refcnt = 1"]
    end

    subgraph VN["v-node 表（内核共享）"]
        V1["v-node<br/>st_size / st_mode / 数据块指针"]
    end

    A3 --> FT1
    B3 --> FT1
    A1 -. "dup2(3, 1) 重定向" .-> FT1
    FT1 --> V1
    FT2 --> V1
```

## 10.1 Unix I/O

Unix I/O 模型的核心思想是**统一性**。所有的 I/O 设备（网络、磁盘、终端）都被模型化为**文件**，所有的输入输出都被等价地看做是**读文件**和**写文件**。

### 核心概念

* **文件描述符 (File Descriptor, fd)**：一个小的非负整数，内核用以标识进程正在访问的文件。
* **默认打开的文件**：Shell 启动进程时，默认打开三个文件：
  * `0` (STDIN_FILENO)：标准输入
  * `1` (STDOUT_FILENO)：标准输出
  * `2` (STDERR_FILENO)：标准错误

### 系统调用 vs 库函数

* **系统调用**（如 `open`, `read`, `write`, `close`）：直接由内核提供服务，涉及用户态到内核态的切换。
* **C 标准 I/O 库**（如 `fopen`, `fread`, `fprintf`）：构建在系统调用之上，提供缓冲机制，效率通常更高，但行为更复杂。

---
## 10.2 文件 (Files)

逻辑上，Unix 文件就是一个 $ m $ 字节的序列：$ B_0, B_1, \dots, B_k, \dots, B\_{m-1} $。所有 I/O 设备（包括网络、磁盘、终端）都建模为文件。

### 文件类型

通过 `stat` 结构体中的 `st_mode` 成员识别：

* **普通文件 (Regular file)**：包含任意数据。文本文件和二进制文件对内核而言没有区别。
* **目录 (Directory)**：包含一组链接的文件，每个链接将一个文件名映射到一个文件。
* **套接字 (Socket)**：用来与另一个进程跨网络通信的文件。
* **命名管道 (FIFO)**：用于进程间通信。
* **符号链接 (Symbolic link)**：指向另一个文件。
* **字符/块设备**：对应系统中的物理设备（如终端、磁盘）。

---
## 10.3 打开和关闭文件

### 1. 打开文件 (`open`)

进程通过调用 `open` 函数来打开一个已存在的文件或创建一个新文件。
```c
#include <sys/types.h>
#include <sys/stat.h>
#include <fcntl.h>

int open(const char *pathname, int flags, mode_t mode);
// 返回：若成功则为新文件描述符，若出错则为 -1
```

* **pathname**：文件名。
* **flags**：指明进程打算如何访问这个文件。
  * `O_RDONLY`：只读。
  * `O_WRONLY`：只写。
  * `O_RDWR`：读写。
  * `O_CREAT`：如果文件不存在，就创建它的一个截断的空文件。
  * `O_TRUNC`：如果文件已经存在，就截断它（清空内容）。
  * `O_APPEND`：在每次写操作前，设置文件位置到文件结尾处。
* **mode**：指定新文件的访问权限位（如 `S_IRUSR`, `S_IWUSR`）。仅当使用 `O_CREAT` 时有效。

**内核数据结构变化**：\
调用 `open` 后，内核会执行以下操作：

1. 分配一个新的**文件表项**。
2. 分配一个新的**v-node 表项**（包含元数据）。
3. 在进程的**描述符表**中分配一个新的描述符，并指向该文件表项。

### 2. 关闭文件 (`close`)
```c
int close(int fd);
// 返回：若成功则为 0，若出错则为 -1
```

关闭一个已关闭的描述符会出错。当进程终止时，内核会自动关闭所有打开的描述符。

---
## 10.4 读和写文件

### 1. 读文件 (`read`)

从描述符为 `fd` 的当前文件位置复制最多 $ n $ 个字节到内存位置 `buf`。
```c
ssize_t read(int fd, void *buf, size_t n);
// 返回：若成功则为读的字节数，若 EOF 则为 0，若出错则为 -1
```

* **返回值 < n**：可能遇到了 EOF，或者从终端读文本行，或者从网络套接字读。
* **返回值 = -1**：发生错误。

### 2. 写文件 (`write`)

从内存位置 `buf` 复制最多 $ n $ 个字节到描述符 `fd` 的当前文件位置。
```c
ssize_t write(int fd, const void *buf, size_t n);
// 返回：若成功则为写的字节数，若出错则为 -1
```

### 3. 文件位置 (File Position)

每个打开的文件都有一个相关联的文件位置 $ k $（初始为 0），表示从文件开头的字节偏移量。

* 读写操作都会自动更新 $ k $。
* 读/写 $ m $ 个字节后，$ k $ 增加 $ m $。

### 4. 用 `lseek` 修改文件位置

应用程序可以通过 `lseek` 显式地修改当前文件位置。
```c
off_t lseek(int fd, off_t offset, int whence);
```

* `whence` 可以是 `SEEK_SET` (开头), `SEEK_CUR` (当前位置), `SEEK_END` (结尾)。
* **注意**：`lseek` 不会引起任何 I/O 操作，它只是更新内核中的文件表项里的偏移量。如果 `offset` 超过了文件长度，随后的写操作将造成**文件空洞 (Hole)**。空洞不占用磁盘块，但读的时候会返回 0 字节。

---
## 10.5 用 RIO 包健壮地读写

在网络编程中，`read` 和 `write` 可能会因为信号中断或缓冲区满而传输少于请求的字节数（称为**不足值 Short Count**）。为了处理这种情况，CSAPP 引入了 RIO (Robust I/O) 包。

### 1. 无缓冲的健壮读写 (针对二进制数据/网络)

直接包装了系统调用，循环直到读满或出错。
```c
// 传送正好 n 个字节，或者返回错误
ssize_t rio_readn(int fd, void *usrbuf, size_t n);
ssize_t rio_writen(int fd, void *usrbuf, size_t n);
```

*原理*：内部维护一个循环，不断调用 `read`/`write`，累加已传输字节数，直到传完 $ n $ 个字节或遇到 EOF/错误。

### 2. 带缓冲的健壮读取 (针对文本行)

为了避免频繁的系统调用（每次读一个字符效率太低），RIO 提供了一个用户级读缓冲区。
```c
typedef struct {
    int rio_fd;                /* 描述符 */
    int rio_cnt;               /* 缓冲区中未读字节数 */
    char *rio_bufptr;          /* 缓冲区中下一个未读字节 */
    char rio_buf[RIO_BUFSIZE]; /* 缓冲区 */
} rio_t;

void rio_readinitb(rio_t *rp, int fd); // 初始化
ssize_t rio_readlineb(rio_t *rp, void *usrbuf, size_t maxlen); // 读一行（含\n）
ssize_t rio_readnb(rio_t *rp, void *usrbuf, size_t n);         // 读 n 个字节
```

**关键机制**：

* `rio_readinitb`：初始化缓冲区，设置 `cnt=0`。
* `rio_readlineb`：从缓冲区取字符。如果缓冲区空了，调用一次 `read` 填满缓冲区（而不是每次读一个字节）。这极大地提高了读取文本行的效率。

---
## 10.6 读取文件元数据

应用程序可以通过 `stat` 和 `fstat` 函数检索到关于文件的信息（元数据）。
```c
#include <unistd.h>
#include <sys/stat.h>

int stat(const char *filename, struct stat *buf);
int fstat(int fd, struct stat *buf);
// 返回：若成功则为 0，若出错则为 -1
```

* `stat` 接受文件名。
* `fstat` 接受文件描述符。

`struct stat`** 重要成员**：

* `st_size`：文件大小（字节）。
* `st_mode`：文件类型和权限位。
  * 宏检测类型：`S_ISREG(m)` (普通文件), `S_ISDIR(m)` (目录), `S_ISSOCK(m)` (套接字)。
* `st_uid` / `st_gid`：所有者 ID / 组 ID。

---
## 10.7 读取目录和内容

目录文件是包含一组链接的文件。每个链接由一个目录项组成，包含一个文件名和一个指向该文件的指针（inode 号）。

### 读取目录

使用 `<dirent.h>` 中的一组函数：
```c
DIR *opendir(const char *name);           // 打开目录，类似 open
struct dirent *readdir(DIR *dirp);        // 读取下一个目录项，类似 read
int closedir(DIR *dirp);                  // 关闭目录，类似 close
```

`struct dirent`** 结构**：
```c
struct dirent {
    ino_t d_ino;       // inode 号
    char d_name[256];  // 文件名
};
```

*注意*：`readdir` 返回的指针指向内部静态数据结构，下次调用会被覆盖。如果需要保存，必须拷贝字符串。

---
## 10.8 共享文件 (Sharing Files)

这是理解 Unix I/O 最关键的部分。内核使用三个相关的数据结构来表示打开的文件：

1. **描述符表 (Descriptor Table)**：每个进程都有独立的描述符表。表项指向文件表。
2. **文件表 (File Table)**：所有进程共享。包含：
   * 当前文件位置 (offset)。
   * 引用计数 (reference count)：指向该表项的描述符总数。
   * 指向 v-node 表项的指针。
3. **v-node 表 (v-node Table)**：所有进程共享。包含 `stat` 结构的大部分信息（如文件大小、权限等）。

### 三种共享场景

#### 场景 A：不同的描述符，不同的文件表项

典型的 `open` 调用两次打开同一个文件。

* **结果**：每个描述符有自己的文件位置。对一个描述符的 `read` 不会影响另一个描述符的位置。
* **引用计数**：两个文件表项的 v-node 引用计数各为 1，但 v-node 本身被共享。

#### 场景 B：父子进程共享文件 (fork)

子进程继承父进程的整个描述符表。

* **结果**：父子进程共享同一个文件表项（即共享同一个文件位置 offset）。
* **影响**：如果父进程读了几个字节，子进程接着读，会从父进程停止的地方继续读。这在 Shell 重定向中非常重要。

#### 场景 C：I/O 重定向 (dup2)
```c
int dup2(int oldfd, int newfd);
```

* **作用**：复制描述符 `oldfd` 到 `newfd`。如果 `newfd` 已打开，先关闭它。
* **结果**：`oldfd` 和 `newfd` 指向同一个文件表项。
* **应用**：Shell 实现 `ls > file.txt` 时，就是打开 `file.txt` 得到 fd 3，然后 `dup2(3, 1)`，使得标准输出指向该文件。

---
## 10.9 I/O 重定向

利用 `dup2` 函数，可以将输出重定向到任意文件。

**示例代码逻辑**：
```c
int fd = open("output.txt", O_WRONLY|O_CREAT|O_TRUNC, 0644);
if (fd != STDOUT_FILENO) {
    if (dup2(fd, STDOUT_FILENO) < 0) {
        unix_error("dup2 error");
    }
    close(fd); // 此时 STDOUT_FILENO 已经指向 output.txt，原来的 fd 可以关闭了
}
printf("Hello World"); // 这句话会写入 output.txt 而不是屏幕
```

---
## 10.10 标准 I/O (Standard I/O)

ANSI C 定义了一组高级 I/O 函数（`fopen`, `fclose`, `fread`, `fwrite`, `scanf`, `printf` 等），称为 **stdio 函数**。

### 特点

* **流 (Stream)**：Stdio 将所有 I/O 抽象为流。
* **缓冲 (Buffering)**：这是 stdio 与 Unix I/O 最大的区别。
  * **全缓冲**：填满缓冲区才进行 I/O（通常用于磁盘文件）。
  * **行缓冲**：遇到换行符 `\n` 才进行 I/O（通常用于终端）。
  * **无缓冲**：立即进行 I/O（如 `stderr`）。

### 混合使用的问题

**规则**：**不要混用** Stdio 函数和 Unix I/O 函数操作同一个流。

* 原因：Stdio 有用户级缓冲区，而 Unix I/O 直接操作内核缓冲区。两者的位置指针不同步，会导致数据混乱或重复读取。
* 如果必须切换，需使用 `fflush` (刷新写缓冲) 或 `fseek`/`rewind` (同步读缓冲)。

---
## 10.11 综合：我该使用哪些 I/O 函数？

| 场景 | 推荐函数 | 理由 |
| :--- | :--- | :--- |
| **网络套接字** | `rio_readn`, `rio_writen` | 需要精确控制字节数，处理不足值，无缓冲。 |
| **读取文本行** | `fgets` 或 `rio_readlineb` | 效率高（有缓冲），处理换行符方便。 |
| **二进制数据/随机访问** | `read`, `write`, `lseek` | 直接控制偏移量，无额外缓冲干扰。 |
| **简单的格式化输出** | `printf`, `fprintf` | 方便格式化，默认行缓冲适合屏幕。 |
| **高性能服务器** | 避免 Stdio | Stdio 的锁机制和复杂缓冲可能在多线程下成为瓶颈。 |

**一般原则**：

* 除非必须使用 Stdio 函数（如 `scanf` 解析复杂格式），否则尽量使用 Unix I/O 或 RIO 包。
* 在网络编程中，始终使用 RIO 包来处理读写，以防止因不足值导致的协议错误。

---
## 10.12 小结

1. **一切皆文件**：Unix I/O 提供了统一的接口访问所有设备。
2. **健壮性**：直接使用 `read`/`write` 可能会遇到不足值，网络编程应使用 RIO 包。
3. **共享机制**：理解描述符表、文件表、v-node 表的关系是理解 `fork`、重定向和多进程文件访问的关键。
4. **缓冲陷阱**：注意区分内核缓冲（Unix I/O）和用户缓冲（Stdio），避免混用。

> [!warning] 实战避坑：不足值（Short Count）、静态缓冲与 FD 泄漏
> - **Socket 读写不能只调用一次 `read`/`write`**：网络数据包分片或信号中断常产生 Short Count，必须循环读写（如 RIO）。
> - **`readdir` 非线程安全**：返回的 `struct dirent *` 指向内部静态区，下次调用即被覆盖，必须及时拷贝字符串。
> - **忘记 `close(fd)` 会耗尽进程描述符上限**：触发 `EMFILE`（Too many open files），导致无法打开新文件、创建 Socket 甚至崩溃。

> [!tip] Android / Linux 实战连接
> - **Android FD 泄漏排查**：Android 每个进程默认 FD 上限通常为 1024 或 4096；忘记关闭文件、`Cursor`、Socket 或 `ParcelFileDescriptor` 会直接导致 App 崩溃，可通过 `adb shell ls -l /proc/<pid>/fd` 快速定位泄漏源。
> - **跨进程传 FD**：Linux Unix Domain Socket（`SCM_RIGHTS`）与 Android **Binder** 都能跨进程传递文件描述符（例如共享 `ashmem` 匿名内存或传递 `Surface`/文件），其底层原理正是让目标进程的新 fd 指向内核中同一个**系统文件表项**。

---

## 🧠 自测闪卡（点击展开）

> [!question]- Q1：同一文件被 `open()` 打开两次，与 `fork()` 后父子进程共享文件，在内核三级表结构上有什么本质区别？
> **答案**：`open()` 打开两次会创建**两个独立的文件表项**（各自维护独立的 `offset`，互不干扰），但指向同一个 v-node 表项；而 `fork()` 后子进程复制父进程描述符表，父子进程的 fd 指向**同一个文件表项**，共享同一个 `offset`（且文件表项引用计数加 1）。

> [!question]- Q2：Shell 执行 `ls > output.txt` 时，底层是如何用 `dup2` 实现输出重定向的？
> **答案**：子进程先 `open("output.txt", ...)` 获得新描述符（如 fd 3），然后调用 `dup2(3, STDOUT_FILENO)` 关闭原标准输出 fd 1 并让 fd 1 指向 fd 3 对应的文件表项，最后 `close(3)`。此后 `ls` 写入标准输出的数据都会自动写入 `output.txt`。

> [!question]- Q3：为什么在网络套接字编程中不推荐混用 Stdio（`fopen`/`fprintf`）和 Unix I/O（`read`/`write`）？
> **答案**：① Stdio 存在用户态读写缓冲，和直接走内核的 Unix I/O 混用会导致文件位置指针不同步、数据丢失或乱序；② 网络套接字是全双工的，Stdio 在读/写切换时有严格的 `fflush`/`fseek` 约束，而套接字不支持 `lseek`，极易引发难以排查的协议阻塞或缓冲错误。

---

## 关联知识（AI 图谱）
- [[01-技术体系/计算机基础/操作系统/持久性与文件系统|OSTEP - 持久性]]
- [[01-技术体系/计算机基础/操作系统/Linux内核|Linux内核]]
