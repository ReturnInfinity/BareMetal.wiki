# Building BareMetal-kernel

## x86_64

Keep in mind that BareMetal-kernel does not have a command-line interface, nor a filesystem. To run anything on it, you will mostly likely end up adding instructions around [this line here](https://github.com/ReturnInfinity/BareMetal-kernel/blob/master/src/x86-64/kernel/kernel.asm#L54).

### Prerequisites
 * [NASM](http://www.nasm.us/) (The Netwide Assembler) - At least version 2.07
 * That's it!

### Script
For your convenience, there is a build script included for Mac OS X and *nix. To execute it, simply run:
```
./build_x86-64.sh
```

## ARMv8

The operating system is still under heavy development. Unfortunately, it can't be run right now.

# Running BareMetal-kernel

The easiest way to get started is with QEMU:
```
qemu-system-x86_64 -machine q35 -cpu core2duo -smp 2 -m 1024 -kernel ./boot.bin -s
```