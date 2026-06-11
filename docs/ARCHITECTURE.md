# TabLinux Architecture Documentation

## Overview

TabLinux is designed as a modular operating system kernel targeting x86/x86_64 architecture.

## Boot Process

1. **Bootloader** (`bootloader/boot.asm`)
   - Multiboot compliant
   - Initializes stack
   - Sets up minimal CPU state
   - Jumps to kernel entry point

2. **Kernel Entry** (`kernel/main.c`)
   - Called by bootloader
   - Initializes kernel subsystems
   - Enters main loop

## Core Components

### Memory Management (`kernel/mm/`)
- **Paging**: Virtual memory implementation
- **Allocator**: Kernel memory allocation
- **Virtual Memory**: Address space management

### Process Management (`kernel/core/`)
- **Scheduler**: CPU time allocation
- **Context Switching**: Process state management
- **System Calls**: User-kernel interface

### File System (`kernel/fs/`)
- **VFS**: Virtual file system layer
- **File Operations**: Read, write, seek
- **Disk I/O**: Block device interface

### Device Drivers (`kernel/drivers/`)
- **Keyboard**: Input handling
- **Disk**: Storage device driver
- **VGA**: Display output
- **PIT**: Timer interrupt handling

### Interrupt Handling (`kernel/arch/`)
- **IDT**: Interrupt descriptor table
- **IRQ Handlers**: Hardware interrupt handlers
- **Exception Handlers**: CPU exception handlers

## Build System

Uses standard Make-based build system:
- Source files compiled to object files
- Linked with linker script
- Creates bootable kernel binary

## Threading Model

- Single-threaded kernel initially
- Preemptive scheduling
- Context switching on timer interrupts

## System Call Interface

Will support standard POSIX-like system calls:
- `open()`, `close()`, `read()`, `write()`
- `fork()`, `exec()`, `exit()`
- `mmap()`, `brk()`
- `getpid()`, `kill()`

## Future Enhancements

- [ ] Multi-core support (SMP)
- [ ] Networking stack (TCP/IP)
- [ ] Graphics subsystem
- [ ] Audio support
- [ ] USB support
