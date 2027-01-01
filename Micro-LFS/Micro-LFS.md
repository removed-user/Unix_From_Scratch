# Micro Linux From Scratch (Book v0.95)

Upstream Guide: `https://restruct.nekoweb.org/ulfs/`

# µLFS - Micro Linux From Scratch (Book v0.95)

µLFS (also known as uLFS) is a minimal, bootable Linux system you can build in at most an hour (way shorter than other similar guides) as a simple base for your own Linux system.

## Why

The points of µLFS is the simplicity and customizability to do things the way you want. µLFS gives the opportunity to add the init managers you want and the system utilities you want. µLFS gives simple defaults and allows you to swap anything out afterwards.

Other guides like LFS force certain choices upon you (like init managers), feel too complex and take days before you can boot in at all.

## Sections

### 0\. Before You Start

-   0.1: What you'll end up with
    
-   0.2: System Requirements
    
-   0.3: Software Requirements
    

### 1\. Initialization

#### 1.1: Preparing the Workspace

-   1.1.1.1: Readying the disk
    
-   1.1.1.2: Using a loop device instead
    
-   1.1.2: Partitions, mkfs, and $ULFS
    

#### 1.2: Setting up the Build Environment

##### 1.2.1: The Directory Structure

-   1.2.1.1: Creating the FHS structure
    
-   1.2.1.2: The usr merge
    

##### 1.2.2: Second Steps

-   1.2.2.1: Environment Variables

### 2: The UserSpace

#### 2.1: Musl

-   2.1.1: Musl Stage 1
    
-   2.1.2: Musl Stage 2
    

#### 2.2: BusyBox

-   2.2.1: Building BusyBox
    
-   2.2.2: Installing BusyBox onto the Root
    

### 3\. The Kernel

-   3.1: Downloading the Linux Kernel Source Code
    
-   3.2: Building and installing the Linux Kernel
    

### 4\. Configuring the System

-   4.1: Basic /etc setup
    
-   4.2: Creating a user account and password
    

### 5\. Making it Boot

#### 5.1: GRUB

-   5.1.1: Installing GRUB
    
-   5.1.2: Configuring GRUB
    

* * *

## Section 0: Before You Start

### 0.1: What You'll End Up With

With µLFS, you will have a Linux system containing these three core components by default:

-   **Linux**: the Linux kernel you know and love
-   **musl**: a C standard library (lightweight alternative to glibc, feel free to replace with glibc)
-   **BusyBox**: a single binary that provides a shell, init manager, and basic system utilities

### 0.2: System Requirements

-   A host Linux system (any x86_64 distribution) (aarch64 may work, here be dragons however.)
-   At least 4GB of free disk space for the build
-   A target disk or loop device with a size of at least 3GB
-   Some time and patience.
-   A minimum of 2 GB of RAM

### 0.3: Software Requirements

The following tools must be present on your host system:

-   `gcc` and `make`
-   `curl` or `wget`
-   `bison`, `flex`, `bc`, `libelf-dev` (needed to build the linux kernel)
-   `grub-install`

On Debian based distributions: `sudo apt install build-essential curl bison flex bc libelf-dev grub2`

On Arch Linux or Artix Linux: `sudo pacman -S base-devel curl grub`

On Gentoo Linux: `sudo emerge -av curl grub`

* * *

## Section 1: Initialization

### 1.1: Preparing the Workspace

#### 1.1.1.1: Readying the disk

First, identify your target disk. Run:

 

```
    lsblk

```

 

You'll see a list of block devices. Your target disk will show up as something like `/dev/sda` or `/dev/nvme0n1`. **Make sure you pick the right one. as everything on it will be erased.**

We'll use `DISK` and `DISKP` as variables to avoid repeating yourself:

 

```
    
```

 

#### 1.1.1.2: Using a loop device instead

If you don't have a spare disk, you can use a loop device (a file that acts like a disk):

 

```
    
```

 

If you wish to run µLFS on a VM, this is the recommended choice.

Everything else in this section works the same.

#### 1.1.2: Partitions, mkfs, and $ULFS

##### **Partition layout**

The most basic layout depends on whether you use UEFI or BIOS:

UEFI systems:

| Partition | Type | Purpose |
| --- | --- | --- |
| 1 | EFI SYSTEM (FAT32) | GRUB/bootloader |
| 2 | Linux | Mounted as / |

The EFI system partition is recommended to be larger than 200MB.

BIOS systems:

| Partition | Type | Purpose |
| --- | --- | --- |
| 1 | Linux | Mounted as / |

It is recommended you specify space for a SWAP partition.

If `/sys/firmware/efi` exists, you're on UEFI.

Use your preferred partitioning tool like `fdisk`, `gparted`, `parted` or `cfdisk`

##### **Format and mount**

Format your root partition with a filesystem of your choice. Example with ext4:

 

```
    mkfs.ext4 
```

 

For UEFI, also format the EFI partition:

 

```
    mkfs.fat -F32 
```

 

##### **Set $ULFS and mount**

It is recommended to set up a ULFS variable to not repeat yourself in commands addressing the µLFS mountpoint

 

```
    
```

 

UEFI only:

 

```
    
```

 

### 1.2: Setting up the Build Environment

#### 1.2.1: The Directory Structure

##### 1.2.1.1: Creating the FHS structure

The FHS (Filesystem Hierarchy Standard) defines where certain types of files live on a Linux system. Create the basic directory structure inside $ULFS with this command:

 

```
    
```

 

##### 1.2.1.2: The usr merge

Modern Linux systems merge `/usr` with the root. Meaning `/bin`, `/lib`, and `/sbin` become symlinks into `/usr`. This is what most distributions do and is generally considered good practice, and it is recommended you do so as well.

 

```
    
```

 

Afterwards `$ULFS/bin/sh` and `$ULFS/usr/bin/sh` will point to the same file.

#### 1.2.2: Second Steps

##### 1.2.2.1: Environment Variables

Before building anything, set these variables. They'll be used throughout the guide.

 

```
    
```

 

Add both to your shell profile if you plan to close the terminal mid-build.

* * *

## Section 2: Building the Userspace

We need two components before the kernel: musl (the C library) and BusyBox (everything else). We build musl twice: once as a host compiler wrapper, once as the real thing installed into your system.

### 2.1: Musl

#### 2.1.1: Musl Stage 1 (host wrapper)

Download and extract musl:

 

```
    curl -fL https://musl.libc.org/releases/musl-1.2.5.tar.gz | tar -xz
    
```

 

Build musl as a host toolchain wrapper. This gives us `musl-gcc`, a drop-in for gcc that links against musl instead of glibc. This lets us build software for the new system without creating a full cross compiler toolchain:

 

```
    ./configure --prefix=
```

 

Add the wrapper to your PATH:

 

```
    
```

 

You should now have `musl-gcc` available.

#### 2.1.2: Musl Stage 2 (target install)

Build musl again, this time for the target system itself:

 

```
    
```

 

This installs musl into your new system's `/usr`, where it'll live at runtime.

### 2.2: BusyBox

#### 2.2.1: Building BusyBox

Download and configure BusyBox:

 

```
    curl -fL https://busybox.net/downloads/busybox-1.38.0.tar.bz2 | tar -xj
    
```

 

Build it statically using the musl wrapper from stage 1:

 

```
    LDFLAGS=
```

 

If you come across compilation errors, try setting `CONFIG_TC=n`, you may also be missing static versions of libraries.

#### 2.2.2: Installing BusyBox onto the Root

Copy the binary and install all applets as symlinks:

 

```
    
```

 

Make it the active init manager:

 

```
    
```

 

* * *

## Section 3: The Kernel

The Linux kernel is the core of any Linux system, we will need to of course install it onto our new system to boot it:

### 3.1: Downloading the Linux Kernel Source

Download the latest (7.0.8 which was recently released as of writing this) stable kernel from [kernel.org](http://kernel.org):

 

```
    curl -fL https://cdn.kernel.org/pub/linux/kernel/v7.x/linux-7.0.8.tar.xz | tar -xJ
    
```

 

Make sure to check [kernel.org](http://kernel.org) for the current stable version.

### 3.2: Building and Installing the Kernel

We recommend you use the default configuration for the Linux Kernel. This command creates a kernel configuration that supports most common hardware:

 

```
    make defconfig

```

 

Kernel must have:

-   CONFIG_DEVTMPFS=y
-   CONFIG\_DEVTMPFS\_MOUNT=y (which is usually met by the default configuration)

Build the kernel:

 

```
    make 
```

 

This will take quite some time. Go make a coffee.

Once done, install the kernel and its modules into your new system:

 

```
    
```

 

The kernel is now at `/boot/vmlinuz` in your new system.

* * *

## Chapter 4: Configuring the System

Your system has software now but no configuration. It has no knowledge on its own name, how to mount disks, or what to run at boot. Let's fix that.

### 4.1: Basic /etc setup

**passwd, group and shadow**: holds information about user accounts, we must initialize this information for the root user ourselves.

```
echo
```

 

**inittab:** tells the BusyBox init manager what to run at startup:

```
cat
```

 

WARNING: /etc/inittab is configuration specific to the BusyBox init manager. If you are using another one, consult that init managers documentation.

**fstab:** tells the kernel what to mount and where. Replace `PARTUUID=xxxx` with your actual root partition PARTUUID (find it using `blkid`): Make sure to replace `ext4` with the filesystem you desire.

```
cat
```

 

**hostname:** Simply write the hostname you wish to give to your system to $ULFS/etc/hostname

 

```
    
```

 

**profile:** sets up a proper environment for every shell:

```
cat
```

 

**os-release:** tells software what linux distribution you are running:

```
cat
```

 

**resolv:** tells the operating system which IP addresses to use as DNS resolvers, usually it is fine to copy it from the host system:

```
cp
```

 

### 4.2: Creating a user account

Set a root password (you will be prompted):

 

```
    
```

 

If you want a non-root user, BusyBox's `adduser` works the same as on any other distribution:

 

```
    
```

 

Make sure to not forget to give the non-root user a password as well.

* * *

## Section 5: Making it Boot

### 5.1: GRUB

NOTE: This Section is intended for people that have decided on using the GRUB bootloader, If you wish to use something else, consult the documentation of your bootloader.

#### 5.1.1: Installing GRUB

First, mount the virtual filesystems so the chroot environment has access to devices and the kernel:

 

```
    mount --
```

 

Install GRUB from outside the chroot (using your host's grub-install): **UEFI**:

```
grub-install \
    --target=x86_64-efi \
    --efi-directory=
```

 

**BIOS/Legacy**:

```
grub-install \
    --target=i386-pc \
    --boot-directory=
```

 

#### 5.1.2: Configuring GRUB

First, learn the UUID and the PARTUUID of the disk you are installing to.

```
blkid -s UUID     -o value 
```

 

Now, create the GRUB config. Replace `PARTUUID=xxxx` with yours:

```
mkdir
```

 

### 5.2: First Boot

Unmount everything cleanly:

 

```
    umount 
```

 

Reboot. If your firmware boots from the disk you installed to, GRUB should appear and drop you into a shell after a few seconds.

Log in as root with the password you set in Section 4.

You have finally made a **Linux** system **From Scratch**. From now on however, you are on your own. Add anything your heart desires!

You may wish to follow the µLFS+ guide made by the same person as this one, It is aimed at helping you add some of the software you expect onto your new µLFS system. You can find the µLFS+ guide at [https://restruct.nekoweb.org/ulfs+/](https://restruct.nekoweb.org/ulfs+/)
