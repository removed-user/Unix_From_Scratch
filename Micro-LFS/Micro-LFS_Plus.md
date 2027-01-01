# Micro Linux From Scratch Addons (Addon Book v0.95 for Main Book v0.95)

Upstream Guide: `https://restruct.nekoweb.org/ulfs+/`

# µLFS+ - Micro Linux From Scratch Addons (Addon Book v0.95 for Main Book v0.95)

µLFS+ (also known as uLFS+) is a addon to the µLFS book that includes more software. Most of this guide assumes it is being ran from the µLFS system.

## What

This is a extension of the µLFS (aka. uLFS) book to include instructions to get common software onto the µLFS system.

## Sections

### 0\. Prerequisites

### 1\. The Start

#### 1.1: Native Musl Toolchain

-   1.1.1: Explanation/Usage
    
-   1.1.2: Binary Installation
    
-   1.1.3: Building from Source
    

#### 1.2: System Utilities

##### 1.2.1: GNU Coreutils

-   1.2.1.1: Building from Source

##### 1.2.2: Uutils

-   1.2.2.1: Building from Source
    
-   1.2.2.2: Binary Installation
    

### 2\. Text Editors

-   2.1: nano
    
-   2.2: vim
    
-   2.3: micro
    

### 3\. Shells

-   3.1: bash
    
-   3.2: zsh
    
-   3.3: fish
    

### 4\. Init Systems

-   4.1: OpenRC
    
-   4.2: runit
    

### 5\. Daemons

#### 5.1: Networking

-   5.1.1: dhcpcd
    
-   5.1.2: iproute2
    
-   5.1.3: wpa_supplicant
    

#### 5.2: Time and Cron

-   5.2.1: chrony (NTP)
    
-   5.2.2: cronie (cron)
    

### 6\. Libraries

-   6.1: zlib
    
-   6.2: ncurses
    
-   6.3: readline
    
-   6.4: openssl / libressl
    
-   6.5: libxml2
    
-   6.6: libpipeline
    

### 7\. Misc

#### 7.1: File Utilities

-   7.1.1: gzip / bzip2 / xz
    
-   7.1.2: file
    
-   7.1.3: findutils
    

#### 7.2: TUI Browsers

-   7.2.1: lynx
    
-   7.2.2: elinks
    
-   7.2.3: w3m
    

#### 7.3: Terminal Utilities

-   7.3.1: less
    
-   7.3.2: groff
    
-   7.3.3: man-db
    
-   7.3.4: tmux
    
-   7.3.5: htop
    

* * *

### Section 0: Prerequisites

Before installing any software in this book, your µLFS system needs a few basic tools:

#### 0.1: curl

curl is required to download source archives throughout this book. BusyBox does not include curl, install it and reboot into µLFS afterwards for 0.2.

```
curl -fL http://github.com/moparisthebest/static-curl/releases/latest/download/curl-amd64 -o 
```

 

Copy certificates from your host computer into the µLFS system:

 

```
    
```

 

Check if you have curl:

```
curl --version

```

 

#### 0.2: GNU Make

**Requires:** the native toolchain from section 1.1, go install it now and come back here!

Since you cannot use `make` to build make, you must use the [build.sh](http://build.sh) script bundled in the GNU make sources:

```
curl -fL http://ftp.gnu.org/gnu/make/make-4.4.1.tar.gz | tar -xz

```

 

After this, all other sections assume GNU make is available.

#### 0.3: cmake

cmake is a build system generator required by fish and other packages.

Skip this and 0.4 for now, come back before section 3.3 (fish)

**Requires:** the native toolchain from section 1.1, openssl (section 6.4)

```
curl -fL http://github.com/Kitware/CMake/releases/download/v3.29.3/cmake-3.29.3.tar.gz | tar -xz

```

 

Note: bootstrap takes a while. `-DCMAKE\_BUILD\_TYPE=Release` is set inside the `--` separator which passes flags to the internal cmake build.

#### 0.4: pkgconf

pkgconf is a pkg-config implementation required by OpenRC and many other build systems.

**Requires:** the native toolchain from section 1.1.

```
curl -fL https://github.com/pkgconf/pkgconf/releases/download/pkgconf-2.9.90/pkgconf-2.9.90.tar.xz | tar -xJ

```

 

Note: the `ln -s` provides the `pkg-config` name that most build systems look for.

* * *

### 1\. The Start

#### 1.1: Native Musl Toolchain

##### 1.1.1: Explanation/Usage

After completing µLFS, your system can run software but cannot compile any new software.

The build tools used in the main book (musl-gcc, make, etc.) live in $ULFS/tools on your host machine however, will not function on your µLFS system.

A native toolchain is a compiler and supporting tools that run on and target your µLFS system directly. With one installed, you can compile software on the µLFS system without needing the original host.

This section covers two ways to get one:

-   Binary installation: download a pre-built musl-targeting toolchain (far faster, recommended for most users)
-   Building from source: compile gcc and binutils yourself against musl (more control, takes longer)

Once installed, you will have a working gcc, as, ld, and related tools available natively.

* * *

#### 1.1.2: Binary Installation

[musl.cc](https://musl.cc) provides pre-built toolchains targeting musl libc, including a native toolchain that runs directly on your µLFS system.

!!WARNING!! The section and onwards assumes the commands are being ran from the µLFS system using the method of your choice (booting to the system, a VM, chroot etc. We recommend chroot.) !!WARNING!!

Download and install the native toolchain:

```
curl -fL http://musl.cc/x86_64-linux-musl-native.tgz | tar -xz

```

 

Boot (or chroot) into your µLFS system and verify the installation:

```
gcc --version

```

 

If gcc prints a version number, the toolchain is working.

Note: if you are on a different architecture, replace `x86_64` with your architecture. See [musl.cc](https://musl.cc) for available downloads.

* * *

#### 1.1.3: Building from Source

`musl-cross-make` is a build system designed to produce musl-targeting toolchains cleanly.

This part will have to be ran from outside of the µLFS system. Download it and build a native toolchain:

```
curl -fL http://github.com/richfelker/musl-cross-make/archive/refs/heads/master.tar.gz | tar -xz

```

 

This will take a while. The toolchain installs directly into `/usr` in the µLFS system.

Note: `$MAKEFLAGS` was set in the main µLFS book. If building fresh, set it with `export MAKEFLAGS="-j$(nproc)"`.

* * *

#### 1.2: System Utilities

BusyBox provides minimal versions of most common utilities. This section covers how to replace them with full GNU or Rust implementations.

##### 1.2.1: GNU Coreutils

GNU Coreutils provides the standard implementations of `ls`, `cp`, `mv`, `cat`, and many others.

**Requires the native toolchain from section 1.1.**

###### 1.2.1.1: Building from Source

```
curl -fL http://ftp.gnu.org/gnu/coreutils/coreutils-9.5.tar.xz | tar -xJ

```

 

* * *

##### 1.2.2: Uutils

Uutils is a Rust reimplementation of GNU Coreutils. It can act as a drop-in replacement.

###### 1.2.2.1: Building from Source

Requires Rust and Cargo. Install Rust first via rustup:

```
curl --proto 
```

 

Then build and install uutils:

```
curl -fL http://github.com/uutils/coreutils/archive/refs/tags/0.8.0.tar.gz | tar -xz

```

 

* * *

###### 1.2.2.2: Binary Installation

Download the pre-built musl binary from GitHub releases:

```
curl -fL http://github.com/uutils/coreutils/releases/download/0.8.0/coreutils-0.8.0-x86_64-unknown-linux-musl.tar.gz  | tar -xz

```

 

* * *

### Section 2: Text Editors

#### 2.1: nano

nano is a simple, beginner-friendly terminal text editor.

**Requires:** ncurses (section 6.2)

```
curl -fL http://www.nano-editor.org/dist/v8/nano-8.3.tar.xz | tar -xJ

```

 

* * *

#### 2.2: vim

vim is a highly configurable text editor with extensive scripting support.

**Requires:** ncurses (section 6.2)

```
curl -fL http://github.com/vim/vim/archive/refs/tags/v9.1.0.tar.gz | tar -xz

```

 

* * *

#### 2.3: micro

micro is a modern terminal text editor with mouse support and syntax highlighting. It is distributed as a static binary with no dependencies.

```
curl -fL https://github.com/micro-editor/micro/releases/download/v2.0.15/micro-2.0.15-linux64-static.tar.gz | tar -xz

```

 

* * *

### Section 3: Shells

#### 3.1: bash

bash is the most common Linux shell, used as the default on most distributions.

**Requires:** readline (section 6.3)

```
curl -fL http://ftp.gnu.org/gnu/bash/bash-5.2.tar.gz | tar -xz

```

 

To make bash your default shell:

```
echo
```

 

* * *

#### 3.2: zsh

zsh is a feature-rich shell with extensive tab completion and customization.

**Requires:** ncurses (section 6.2)

```
curl -fL http://www.zsh.org/pub/zsh-5.9.tar.xz | tar -xJ

```

 

* * *

#### 3.3: fish

fish is a user-friendly shell with autosuggestions and syntax highlighting out of the box. It is written in C++ and Rust and requires cmake to build.

**Requires:** ncurses (section 6.2), cmake (section 0.3)

```
curl -fL http://github.com/fish-shell/fish-shell/releases/download/3.7.1/fish-3.7.1.tar.xz | tar -xJ

```

 

* * *

### 4\. Init Systems

#### 4.1: Officially Supported

##### 4.1.1: OpenRC

OpenRC is a dependency-based init system used by Gentoo. It acts as a service manager running on top of a PID 1 (BusyBox init in this case).

Requirements: Python 3, ninja, meson (these are left as exercises to the reader)

```
curl -fL http://github.com/OpenRC/openrc/archive/refs/tags/0.63.1.tar.gz | tar -xz

```

 

Create the required directory structure:

```
mkdir
```

 

Tell BusyBox init to start OpenRC by adding these lines to `/etc/inittab`:

```
::sysinit:/sbin/openrc sysinit
::
```

 

* * *

##### 4.1.2: runit

runit is a small, fast init system and service supervisor used by Void Linux. It replaces PID 1 entirely.

```
curl -fL http://smarden.org/runit/runit-2.1.2.tar.gz | tar -xz

```

 

Create the three runit stages:

```
mkdir
```

 

Set runit as PID 1:

```
rm
```

 

Or pass `init=/sbin/runit-init` as a kernel parameter in your bootloader configuration.

* * *

### 5\. Daemons

#### 5.1: Networking

Service files will be shown for OpenRC, BusyBox and runit. Replace interface names (`eth0`, `wlan0`) with yours. Run `ip link` to list them.

##### 5.1.1: dhcpcd

```
curl -fL http://github.com/NetworkConfiguration/dhcpcd/releases/download/v10.0.8/dhcpcd-10.0.8.tar.xz | tar -xJ

```

 

**BusyBox inittab:** add to `/etc/inittab`:

```
::once:/sbin/dhcpcd eth0

```

 

**OpenRC:**

```
cat
```

 

**runit:**

```
mkdir
```

 

Note: `-B` keeps dhcpcd in the foreground, if any issues occur it may make the system unable to boot.

* * *

##### 5.1.2: iproute2

iproute2 provides `ip`, `ss`, `tc`, and other network utilities. Not a daemon.

Requires: bison (left as a exercise for the reader)

```
curl -fL http://mirrors.edge.kernel.org/pub/linux/utils/net/iproute2/iproute2-6.9.0.tar.xz | tar -xJ

```

 

* * *

##### 5.1.3: wpa_supplicant

Requires openssl (section 6.4) and libnl3 (exercise for the reader).

```
curl -fL http://w1.
```

 

Create `/etc/wpa_supplicant.conf`:

```
cat
```

 

**BusyBox inittab:** add to `/etc/inittab`:

```
::respawn:/usr/local/sbin/wpa_supplicant -i wlan0 -c /etc/wpa_supplicant.conf

```

 

**OpenRC:**

```
cat
```

 

**runit:**

```
mkdir
```

 

Replace `wlan0` with your wireless interface. If using wpa\_supplicant alongside dhcpcd, start wpa\_supplicant first.

* * *

#### 5.2: Time And Cron

##### 5.2.1: chrony

chrony is an NTP implementation for keeping system time synchronized.

```
curl -fL http://chrony-project.org/releases/chrony-4.5.tar.gz | tar -xz

```

 

Create `/etc/chrony.conf`:

```
cat
```

 

**BusyBox inittab:**

```
::once:/usr/sbin/chronyd

```

 

**OpenRC:**

```
cat
```

 

**runit:**

```
mkdir
```

 

Note: `-d` keeps chrony in the foreground for runit.

* * *

##### 5.2.2: cronie

cronie is a cron daemon for scheduling tasks.

```
curl -fL http://github.com/cronie-crond/cronie/releases/download/cronie-1.7.2/cronie-1.7.2.tar.gz | tar -xz

```

 

**BusyBox inittab:**

```
::respawn:/usr/sbin/crond -n

```

 

**OpenRC:**

```
cat
```

 

**runit:**

```
mkdir
```

 

Note: `-n` keeps crond in the foreground.

* * *

### 6\. Libraries

#### 6.1: zlib

zlib is a compression library used by most software that handles compressed data.

```
curl -fL http://zlib.net/zlib-1.3.1.tar.gz | tar -xz

```

 

* * *

#### 6.2: ncurses

ncurses provides terminal UI capabilities. The `--enable-widec` flag adds wide character support required by many programs.

```
curl -fL http://invisible-island.net/archives/ncurses/ncurses-6.5.tar.gz | tar -xz

```

 

* * *

#### 6.3: readline

readline provides interactive line editing. Required by bash, python, and many other programs.

```
curl -fL http://ftp.gnu.org/gnu/readline/readline-8.2.tar.gz | tar -xz

```

 

* * *

#### 6.4: openssl / libressl

Choose one. Both provide TLS and cryptographic primitives. LibreSSL is the OpenBSD fork with a smaller, more audited codebase.

**OpenSSL:**

```
curl -fL http://www.openssl.org/source/openssl-3.3.0.tar.gz | tar -xz

```

 

**LibreSSL (alternative):**

```
curl -fL http://ftp.openbsd.org/pub/OpenBSD/LibreSSL/libressl-3.9.2.tar.gz | tar -xz

```

 

* * *

#### 6.5: libxml2

libxml2 is an XML parsing library used by many desktop and system tools. `--without-python` skips the Python bindings.

```
curl -fL http://download.gnome.org/sources/libxml2/2.12/libxml2-2.12.6.tar.xz | tar -xJ

```

 

* * *

#### 6.6: libpipeline

libpipeline is a C library for manipulating pipelines of subprocesses. Required by man-db.

```
curl -fL http://download.savannah.gnu.org/releases/libpipeline/libpipeline-1.5.7.tar.gz | tar -xz

```

 

* * *

### 7\. Misc

#### 7.1: File Utilities

##### 7.1.1: gzip / bzip2 / xz

bzip2 seems to have a issue where -j>1 does not build correctly.

```
curl -fL http://ftp.gnu.org/gnu/gzip/gzip-1.13.tar.gz | tar -xz

```

 

* * *

##### 7.1.2: file

```
curl -fL http://astron.com/pub/file/file-5.45.tar.gz | tar -xz

```

 

* * *

##### 7.1.3: findutils

```
curl -fL http://ftp.gnu.org/gnu/findutils/findutils-4.10.0.tar.xz | tar -xJ

```

 

* * *

#### 7.2: TUI Browsers

##### 7.2.1: lynx

```
curl -fL http://invisible-island.net/archives/lynx/tarballs/lynx2.9.2.tar.bz2 | tar -xj

```

 

* * *

##### 7.2.2: elinks

```
curl -fL http://github.com/rkd77/elinks/releases/download/v0.17.1/elinks-0.17.1.tar.xz | tar -xJ

```

 

* * *

##### 7.2.3: w3m

```
curl -fL http://github.com/tats/w3m/archive/refs/tags/v0.5.3+git20230121.tar.gz | tar -xz

```

 

* * *

#### 7.3: Terminal Utilities

##### 7.3.1: less

```
curl -fL http://www.greenwoodsoftware.com/less/less-661.tar.gz | tar -xz

```

 

* * *

#### 7.3.2: groff

groff is the GNU document formatting system. Required by man-db to render man pages.

```
curl -fL http://ftp.gnu.org/gnu/groff/groff-1.23.0.tar.gz | tar -xz

```

 

* * *

##### 7.3.3: man-db

Requirements: GNU groff (Section 7.3.2), less (Section 7.3.1), libpipeline (Section 6.6)

```
curl -fL http://download.savannah.gnu.org/releases/man-db/man-db-2.12.1.tar.xz | tar -xJ

```

 

* * *

##### 7.3.4: tmux

tmux requires libevent. Build it first:

```
curl -fL http://github.com/libevent/libevent/releases/download/release-2.1.12-stable/libevent-2.1.12-stable.tar.gz | tar -xz

```

 

* * *

##### 7.3.5: htop

Requires: ncurses

```
curl -fL http://github.com/htop-dev/htop/releases/download/3.3.0/htop-3.3.0.tar.xz | tar -xJ

```
