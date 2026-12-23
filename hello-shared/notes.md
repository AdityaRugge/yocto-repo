# Cross-Compiled C Application and Shared Library

## 1. Project Overview

For this assignment, I built a basic C application and a shared library, cross-compiled them for the AArch64 Linux architecture, and used ELF inspection tools to verify that everything linked together properly. 

The main executable calls a `print_message()` function housed inside a shared library (`libmessage.so`), which simply outputs:

```text
Hello from a shared library!
```

---

## 2. Development Environment

I completed the build and verification on an Ubuntu Linux system. Before starting, I checked my host environment and toolchain versions using the prefix `aarch64-linux-gnu-`:

* **Host Architecture (`uname -m`):**
  ```text
  aarch64
  ```
* **GNU Make (`make --version`):**
  ```text
  GNU Make 4.4.1
  Built for aarch64-unknown-linux-gnu
  ```
* **Cross-Compiler (`aarch64-linux-gnu-gcc --version`):**
  ```text
  aarch64-linux-gnu-gcc (Ubuntu 15.2.0-16ubuntu1) 15.2.0
  ```
* **ELF Inspection Tool (`aarch64-linux-gnu-readelf --version`):**
  ```text
  GNU readelf (GNU Binutils for Ubuntu) 2.46
  ```

---

## 3. Project Structure

The project directory starts with four source and build files:

```text
hello-shared/
├── Makefile
├── main.c
├── message.c
└── message.h
```

Once compiled, the build process outputs the final executable, the shared library, and two intermediate object files: `hello`, `libmessage.so`, `main.o`, and `message.o`.

---

## 4. Source Code

### `message.h`
This header file exposes the function declaration so the main program knows it exists.

```c
#ifndef MESSAGE_H
#define MESSAGE_H

void print_message(void);

#endif
```

### `message.c`
Here is the actual implementation of `print_message()`, which relies on the C standard library's `printf()` function.

```c
#include <stdio.h>
#include "message.h"

void print_message(void)
{
    printf("Hello from a shared library!\n");
}
```

### `main.c`
The main application simply includes the header and invokes the library function.

```c
#include "message.h"

int main(void)
{
    print_message();

    return 0;
}
```

---

## 5. Makefile Configuration

To automate the cross-compilation, I set up the following `Makefile`:

```makefile
CROSS_COMPILE ?= aarch64-linux-gnu-
CC = $(CROSS_COMPILE)gcc

CFLAGS = -Wall -Wextra -fPIC
LDFLAGS = -Wl,-rpath,'$$ORIGIN'

TARGET = hello
LIBRARY = libmessage.so

all: $(TARGET) $(LIBRARY)

message.o: message.c message.h
	$(CC) $(CFLAGS) -c message.c -o message.o

$(LIBRARY): message.o
	$(CC) -shared -o $(LIBRARY) message.o

main.o: main.c message.h
	$(CC) $(CFLAGS) -c main.c -o main.o

$(TARGET): main.o $(LIBRARY)
	$(CC) -o $(TARGET) main.o -L. -lmessage $(LDFLAGS)

clean:
	rm -f *.o $(TARGET) $(LIBRARY)

.PHONY: all clean
```

### Key Compiler Flags Used

| Option | Purpose |
| :--- | :--- |
| `-fPIC` | Generates position-independent code, which is required for shared libraries. |
| `-c` | Compiles the C source files into object files without linking yet. |
| `-shared` | Packages the object file into a shared library (`.so`). |
| `-L.` | Tells the linker to look in the current directory for libraries. |
| `-lmessage` | Links the executable against `libmessage.so`. |
| `$ORIGIN` | Embeds a relative runtime search path pointing to the executable's own folder. |

---

## 6. Building the Project

First, I exported the toolchain prefix and ran `make clean` to ensure I was starting from a blank slate:

```bash
export CROSS_COMPILE=aarch64-linux-gnu-
make clean
```

Output:
```text
rm -f *.o hello libmessage.so
```

Next, I ran `make` to compile the object files, build the shared library, and link the final executable:

```bash
make
```

The build executed cleanly with the following commands:
```text
aarch64-linux-gnu-gcc -Wall -Wextra -fPIC -c main.c -o main.o
aarch64-linux-gnu-gcc -Wall -Wextra -fPIC -c message.c -o message.o
aarch64-linux-gnu-gcc -shared -o libmessage.so message.o
aarch64-linux-gnu-gcc -o hello main.o -L. -lmessage -Wl,-rpath,'$ORIGIN'
```

---

## 7. Verifying the Target Architecture

To make sure both binaries were actually compiled for 64-bit ARM (`aarch64`), I checked them using the `file` utility:

```bash
file hello
```
```text
hello: ELF 64-bit LSB pie executable, ARM aarch64, version 1 (SYSV), dynamically linked, interpreter /lib/ld-linux-aarch64.so.1, BuildID[sha1]=65c1712f89d703a3a74cf69fe934d2cf5b469689, for GNU/Linux 3.7.0, not stripped
```

```bash
file libmessage.so
```
```text
libmessage.so: ELF 64-bit LSB shared object, ARM aarch64, version 1 (SYSV), dynamically linked, BuildID[sha1]=15475180877f5a31658baadf7d565d28eed7dd96, not stripped
```

Both outputs confirm that the executable and shared object target the 64-bit AArch64 architecture as expected.

---

## 8. Inspecting Dynamic Dependencies

Next, I used `readelf` to examine the dynamic section of the `hello` executable:

```bash
aarch64-linux-gnu-readelf -d hello
```

Relevant output:
```text
(NEEDED) Shared library: [libmessage.so]
(NEEDED) Shared library: [libc.so.6]
(RUNPATH) Library runpath: [$ORIGIN]
```

This confirms two key things: `hello` explicitly depends on both our custom library (`libmessage.so`) and the C standard library (`libc.so.6`), and its `RUNPATH` is set to `$ORIGIN` so the dynamic loader knows to check the executable's own directory at runtime.

I ran the same check on `libmessage.so` to verify its dependencies:

```bash
aarch64-linux-gnu-readelf -d libmessage.so
```

Relevant output:
```text
(NEEDED) Shared library: [libc.so.6]
```

Because `libmessage.so` calls `printf()`, it correctly lists `libc.so.6` as a required shared library.

---

## 9. Checking Symbol Resolution

To verify how `print_message()` is linked between the two files, I inspected their symbol tables. 

In the `hello` executable:
```bash
aarch64-linux-gnu-readelf -Ws hello | grep print_message
```
```text
6: 0000000000000000 0 FUNC GLOBAL DEFAULT UND print_message
74: 0000000000000000 0 FUNC GLOBAL DEFAULT UND print_message
```
The `UND` (undefined) flag shows that `hello` expects `print_message` to be provided externally at runtime rather than containing the code itself.

Checking `libmessage.so` tells the other half of the story:
```bash
aarch64-linux-gnu-readelf -Ws libmessage.so | grep print_message
```
```text
8: 00000000000005e8 32 FUNC GLOBAL DEFAULT 11 print_message
65: 00000000000005e8 32 FUNC GLOBAL DEFAULT 11 print_message
```
Here, the symbol is properly defined (in section `11`), confirming that `hello` will resolve the function from `libmessage.so` via dynamic linking.

---

## 10. Verifying the Runtime Search Path

Finally, I filtered the dynamic headers specifically for `RPATH` or `RUNPATH`:

```bash
aarch64-linux-gnu-readelf -d hello | grep -E 'RPATH|RUNPATH'
```
```text
(RUNPATH) Library runpath: [$ORIGIN]
```

Because `\$ORIGIN` resolves to whatever directory `hello` is launched from, both files can simply be copied into the same folder on a target ARM64 Linux system and run without needing hardcoded paths or environment variable tweaks.

---

## 11. Homework Questions

**Q1. Which compiler option produces position-independent code?**  
`-fPIC`. It ensures the compiled machine code can execute properly regardless of where the dynamic loader places the shared library in memory.

**Q2. Why does compiling successfully on a Linux PC not necessarily mean the program can run on that PC?**  
Cross-compiling targets a specific CPU architecture rather than the host machine's architecture. For instance, an `x86_64` PC can compile AArch64 binaries without errors, but it won't be able to execute them natively without emulation. (In my case, my Ubuntu host actually runs on `aarch64`, matching the compiled output.)

**Q3. Which `NEEDED` entry identifies the shared library?**  
`libmessage.so`

**Q4. Where is `print_message` undefined and defined?**  
It is **undefined (`UND`)** in the `hello` executable and **defined** inside `libmessage.so`.

**Q5. Which library supplies `printf()`?**  
`libc.so.6` (the GNU C standard library).

**Q6. How does the runtime loader find `libmessage.so`?**  
It reads the `\(ORIGIN` entry in the executable's `RUNPATH`, which tells the loader to look inside the same directory where `hello` is located.  ---  ## 12. Summary & Conclusion  All required host-side development and ELF verification steps were completed:  - [x] Wrote `main.c`, `message.h`, `message.c`, and the `Makefile` - [x] Cross-compiled `libmessage.so` and `hello` using the `aarch64-linux-gnu-` toolchain - [x] Verified AArch64 ELF headers with `file` - [x] Confirmed `NEEDED` libraries, symbol definitions, and `\)ORIGIN` `RUNPATH` via `readelf`

*(Note: Testing directly on separate Raspberry Pi hardware was skipped since it was optional for this assignment.)*

Overall, inspecting the compiled ELF binaries clearly shows how dynamic linking works in practice—separating the function call in `hello` from its implementation in `libmessage.so` while giving the runtime loader a portable way to connect them.

