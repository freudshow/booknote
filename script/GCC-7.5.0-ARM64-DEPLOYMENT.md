# GCC 7.5.0 Cross-Compiler Deployment

Date: 2026-12-16
Host OS: Debian GNU/Linux 13 (trixie)
Host architecture: `aarch64` / ARM64
Target: NXP i.MX6UL terminal, ARMv7 hard-float Linux

## Objective

Deploy a GCC 7.5.0 cross compiler that runs natively on this Debian ARM64 host and produces binaries for the product's i.MX6UL target.

The required compiler command is:

```sh
arm-linux-gnueabihf-gcc
```

The compiler executable itself must be an ARM64/AArch64 executable. It must not be the original x86_64-hosted compiler run through emulation.

## Source toolchain

The original product toolchain was inspected on:

```text
floyd@100.92.166.97:/home/floyd/soft/gcc-linaro-7.5.0-2019.12-x86_64_arm-linux-gnueabihf
```

Important product settings found from the original compiler:

```text
GCC version: 7.5.0 (Linaro GCC 7.5-2019.12)
Target triple: arm-linux-gnueabihf
Architecture: armv7-a
Floating point ABI: hard
FPU: vfpv3-d16
Instruction mode: thumb
Tune: cortex-a9
```

The original target sysroot was retained and reused:

```text
/home/floyd/soft/gcc-linaro-7.5.0-2019.12-x86_64_arm-linux-gnueabihf/arm-linux-gnueabihf/libc
```

This sysroot contains the product headers, startup objects, libraries, and ARM dynamic loader needed to link applications for the terminal.

## Deployment progress

### 1. Inspected the host

Confirmed that the current system is ARM64:

```text
Linux rpi5 ... aarch64
Debian GNU/Linux 13 (trixie)
```

The original Linaro binaries were confirmed to be x86-64 executables, so they were not suitable as the final native compiler.

### 2. Installed native target binutils

Installed Debian's native ARM cross-binutils package:

```sh
sudo apt-get install binutils-arm-linux-gnueabihf
```

This provides native ARM-target tools such as:

```text
arm-linux-gnueabihf-as
arm-linux-gnueabihf-ld
arm-linux-gnueabihf-ar
arm-linux-gnueabihf-nm
arm-linux-gnueabihf-objcopy
arm-linux-gnueabihf-readelf
```

### 3. Obtained GCC 7.5.0 source

Downloaded and verified the official GCC 7.5.0 source archive:

```text
/home/floyd/soft/gcc-7.5.0-arm64-build/src/gcc-7.5.0.tar.xz
```

The archive was assembled using HTTP range downloads because the network connection repeatedly stalled during a normal large-file download.

Verification performed:

```sh
xz -t /home/floyd/soft/gcc-7.5.0-arm64-build/src/gcc-7.5.0.tar.xz
```

The resulting archive size is 62,783,088 bytes.

### 4. Configured a native ARM64-hosted cross compiler

The source and build directories are:

```text
Source: /home/floyd/soft/gcc-7.5.0-arm64-build/src/gcc-7.5.0
Build:  /home/floyd/soft/gcc-7.5.0-arm64-build/build/gcc-7.5.0
```

The compiler was configured with:

```text
Build/host: aarch64-linux-gnu
Target: arm-linux-gnueabihf
GCC version: 7.5.0
Languages: C, C++
Target architecture: armv7-a
Float ABI: hard
FPU: vfpv3-d16
Mode: thumb
Tune: cortex-a9
Multilib: disabled
Bootstrap: disabled
Sysroot: existing product ARM sysroot
```

The build used three parallel jobs on the ARM64 host.

### 5. Installed the compiler

The native compiler was installed at:

```text
/opt/gcc-linaro-7.5.0-arm64
```

The main compiler programs are:

```text
/opt/gcc-linaro-7.5.0-arm64/bin/arm-linux-gnueabihf-gcc
/opt/gcc-linaro-7.5.0-arm64/bin/arm-linux-gnueabihf-g++
```

The compiler and its internal programs were checked with `file` and are confirmed to be native AArch64 executables, for example:

```text
ELF 64-bit LSB executable, ARM aarch64
```

### 6. Added shell environment configuration

The system-wide environment file is:

```text
/etc/profile.d/gcc-linaro-7.5.0.sh
```

Its effective configuration is:

```sh
unset QEMU_LD_PREFIX
export PATH=/opt/gcc-linaro-7.5.0-arm64/bin:$PATH
```

The user's Bash startup file sources this configuration:

```text
/home/floyd/.bashrc
```

Open a new terminal to load the settings, or run:

```sh
source /etc/profile.d/gcc-linaro-7.5.0.sh
```

## Final usage

Check the selected compiler:

```sh
command -v arm-linux-gnueabihf-gcc
file "$(command -v arm-linux-gnueabihf-gcc)"
arm-linux-gnueabihf-gcc --version
arm-linux-gnueabihf-gcc -dumpmachine
```

Expected results:

```text
/opt/gcc-linaro-7.5.0-arm64/bin/arm-linux-gnueabihf-gcc
ELF 64-bit ... ARM aarch64
arm-linux-gnueabihf-gcc (GCC) 7.5.0
arm-linux-gnueabihf
```

Build a C application:

```sh
arm-linux-gnueabihf-gcc -O2 -o my_app my_app.c
```

Build a C++ application:

```sh
arm-linux-gnueabihf-g++ -O2 -std=c++11 -o my_app my_app.cpp
```

## Verification results

C and C++ test programs were compiled and linked successfully.

The generated files were verified as:

```text
ELF 32-bit LSB executable, ARM, EABI5
ARMv7
hard-float ABI
Tag_ABI_VFP_args: VFP registers
```

The resulting target binaries use:

```text
Interpreter: /lib/ld-linux-armhf.so.3
Target: ARMv7 hard-float Linux
```

The native compiler itself is AArch64, while the generated applications are 32-bit ARM binaries for the i.MX6UL.

## Important distinction

There are now two GCC 7.5.0-related installations:

1. **Native ARM64-hosted compiler — active/default**

   ```text
   /opt/gcc-linaro-7.5.0-arm64
   ```

   Its compiler executable is AArch64 and runs directly on this Debian ARM64 system.

2. **Original x86_64-hosted Linaro toolchain — retained**

   ```text
   /home/floyd/soft/gcc-linaro-7.5.0-2019.12-x86_64_arm-linux-gnueabihf
   ```

   This original installation is retained as a reference and for its product sysroot. It is no longer first in `PATH` and is not used by the normal compiler command.

The active command `arm-linux-gnueabihf-gcc` now resolves to the native AArch64-hosted compiler.

## Build logs and source files

Build artifacts and logs are stored under:

```text
/home/floyd/soft/gcc-7.5.0-arm64-build
```

Notable files:

```text
configure.log
build.log
install.log
src/gcc-7.5.0.tar.xz
src/gcc-7.5.0/
build/gcc-7.5.0/
```

## Notes

- GCC 7.5.0 is an old compiler release. It is being used deliberately for compatibility with the existing product toolchain.
- The target sysroot is from the product's original Linaro toolchain, which is important for ABI and library compatibility with the i.MX6UL terminal.
- The compiler was built with C and C++ support. Fortran and GDB were not part of this native rebuild.
- The target system is ARM32 hard-float; the host system is ARM64. These are different architectures, as expected for a cross compiler.
