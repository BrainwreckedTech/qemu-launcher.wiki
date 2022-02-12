# Settings Research Documentation

This is largely documentation of the `--pcfrom` option and why decisions were made they way that they were.

## HVF/KVM Accelleration

HVF/KVM Accelleration causes problem with older code.  Since the "turn-around" for safe usage is 2000, `qcl` won't enable KVM acceleration by default until `--pcfrom 2001` is used.  The options `--nohvf`, `--nokvm`, `--usehvf`, and `--usekvm` can be used to override decisions made by `qcl`.  (HVF and KVM are synonymous to `qcl` -- it will use the appropriate accelerator for the platform it's running on.)

| Operating System   | RTR  | KVM Problems |
|--------------------|:----:|--------------|
| Windows 95         | 1995 | Assumed from Windows 98 |
| Red Hat Linux 5.0  | 1997 | Hangs the cirrus driver |
| Windows 98         | 1998 | Crashes NDIS (networking) |
| Turbo Linux 6.0    | 2000 | Hangs the cirrus driver.  Hangs LILO. |
| Windows 2000       | 2000 | No problems |
| Mandrake Linux 8.1 | 2001 | No problems |
| Fedora Core 1      | 2003 | No problems |
| SuSE Linux 9.3     | 2003 | No problems |

## CPU selection

CPU parameters are pretty much an exact reflection of what was available at the time.  Operating systems give a large leeway to the processors they run on.

QEMU does not provide a `pentium4` option.  This is probably due to the then-exclusive (i786/pentium4) instruction set not seeing much use in the 32-bit space, with everyone sticking with the Pentium III (i686) instead.  The Pentium 4 was released in 2000, and Hyper Threading was introduced in 2004.  But with no pentium4 target in QEMU, there _is_ a bit of a gap.

(The i786/pentium4 instruction set sees full use in all 64-bit CPUs as they are part of the x86_64_v1 spec.)

While AMD released the AMD Athlon 64 in 2003, there is no `ahtlon64` target.  There _is_ an `athlon` target, but it's the original 32-bit one from 1999.  The next-best thing from QEMU is Opteron_G1.

As far as the `athlon` target is concerned, that's passed on in favor of Pentium III since AMD has announced that it even they will be dropping 3DNow! instructions from their future processors.

Core count clamping is based on real _consumer_ hardware.  For Windows 95/98/ME, this really should not be overridden as they were never designed with SMP in mind.  Windows 2000 _was_ designed with SMP in mind. but the Professional version is restricted to 2 CPUs. (The concept of multi-core CPUs was not a thing when Windows 2000 was released, so the only way to do SMP was more CPUs.)  Older Linuxes will also not support SMP if that wasn't a thing when the OS was released.  (There will usually be an SMP kernel option if your legacy Linux distro supports it.)

Keep in mind that `qcl` will only "clamp" core counts.  This means that if auto-detection suggests running with 4 cores, it will not bump up the core count to 12 because you want to run a Westmere or later CPU.  But if you want to run a pentium3 CPU, `qcl` will take that 4-core auto-detection and bump it down to 1.

You can force a core count with `--cores <n>` if you do not like what `qcl` suggests.

| Year | CPU         | Cores |
|------|-------------|:-----:|
| 1993 | pentium     |   1   |
| 1997 | pentium2    |   1   |
| 1999 | pentium3    |   1   |
| 2004 | Opteron_G1  |   1   |
| 2006 | Conroe      |   2   |
| 2007 | Penryn      |   4   |
| 2008 | Nahalem     |   8   |
| 2010 | Westmere    |  12   |
| 2011 | SandyBridge |  12   |
| 2013 | Haswell     |  12   |

VirtIO was introduced in 2013, so hardware targeting stops here in favor of using VirtIO.

## RAM Capacity

`qcl` tries to represent what was available at the time while also considering OS limitations.

Windows 95/98/ME all have a bug that occurs when there's 480MB or more of RAM.

| Year | Low Max | 2nd Highest Max | Max Max | qcl default |
|------|---------|-----------------|---------|-------------|
| 1995 | 64MB    | 64MB            | 64MB    | 64MB        |
| 1996 | 64MB    | 128MB           | 512MB   | 128MB       |
| 1997 | 128MB   | 256MB           | 512MB   | 256MB       |
| 1998 | 128MB   | 384MB           | 512MB   | 384MB       |
| 1999 | 256MB   | 768MB           | 1GB     | 448MB       |
| 2000 | 384MB   | 768MB           | 1.5GB   | 768MB       |
| 2001 | 768MB   | 1GB             | 1.5GB   | 1GB         |
| 2002 | 1GB     | 1.5GB           | 1.5GB   | 2GB         |
| 2003 | 2GB     | 3GB             | 4GB     | 3GB         |
| 2004 |         |                 |         | 4GB         |
| 2005 |         |                 |         | 8GB         |

After 2005 `qcl` sets the RAM limiter to 999999999
## GPU Selection

While choosing a CPU can be done largely independent of the operating system in use, GPU selection relies more on what drivers operating sytems bundled at the time.  Unfortunately, QEMU does not offer much in the way of emulating real hardware.  The `ati-vga` options are mostly aimed at Macs and are rendered moot as options by VESA (VGA) support.

While Windows can _technically_ run with QEMU's VGA, graphics rendering is done by a "fallback" VGA driver that is extremely slow and limited up through Windows XP.  Windows Vista has proper VESA support.

Early Linux support for QEMU's VGA can be even worse.  While it _does_ run, the resolution is extremely low (320x240).  Proper support of QEMU's VGA comes with the `vesa` driver in XFree86.

| Operating System | RTR  | cirrus-vga | ati-vga<br>model=rage128p | ati-vga<br>model=rv100 | VGA  |
|------------------|:----:|:----------:|:-------------------------:|:----------------------:|:----:|
| Windows 95       | 1995 | :ok:       | :clock10:                 | :clock10:              |      |
| Red Hat 5.0      | 1997 | :shit:     | :clock10:                 | :clock10:              | :x:  |
| Windows 98       | 1998 | :ok:       | :clock10:                 | :clock10:              |      |
| Turbo Linux 6.0  | 2000 | :shit:     | :x:                       | :clock10:              |      |
| Windows 2000 Pro | 2000 | :ok:       | :x:                       | :clock10:              |      |
| Windows XP       | 2001 | :ok:       | :x:                       | :x:                    |      |
| Mandrake 8.1     | 2001 | :ok:       | :x:                       | :x:                    |      |
| Arch Linux 0.1   | 2002 |            |                           |                        | :ok: |
| Fedora Core 1    | 2003 |            | :shit:                    | :shit:                 | :ok: |
| SuSE 9.3 Pro     | 2005 |            | :ok:                      | :ok:                   | :ok: |

:x: = No drivers / does not work at all • :clock10: = OS pre-dates GPU • :shit: = Card supported but emulation flawed • :ok: = Fully works.

## Networking

Networking also relies on OS support.  While Windows support for NE2000 is good, Linux support for the card is bleh.  Good NIC support between the two starts with the AMD PCnet card.  The Realtek 8139 also has good support on both Linux and Windows. 

`qcl` uses `ne2k_pci` up to `--pcfrom 1996` and uses `pcnet` for `--pcfrom 1997` and `--pcfrom 1998`

`qcl` implements `rtl8139` starting with `--pcfrom 2000`

These choices can be overridden with the `--ne2k`, `--pcnet`, and `--realtek` options.

| Operating System | RTR  | ne2k_pci<br>1988 | pcnet<br>1996 | rtl8139<br>1999 | e1000e<br>2013 |
|------------------|:----:|:----------------:|:-------------:|:---------------:|:--------------:|
| Windows 95       | 1995 | :ok:             | :clock10:     | :clock10:       | :clock10:      |
| Red Hat 5.0      | 1997 | :x:              | :ok:          | :clock10:       | :clock10:      |
| Windows 98       | 1998 | :ok:             | :ok:          | :clock10:       | :clock10:      |
| Turbo Linux 6.0  | 2000 | :x:              | :ok:          | :ok:            | :clock10:      |
| Windows 2000 Pro | 2000 | :ok:             | :ok:          | :ok:            | :clock10:      |
| Windows XP       | 2001 | :ok:             | :ok:          | :ok:            | :clock10:      |
| Mandrake 8.1     | 2001 |                  | :ok:          | :ok:            | :clock10:      |
| Arch Linux 0.1   | 2002 |                  |               |                 | :clock10:      |
| Fedora Core 1    | 2003 |                  | :ok:          | :ok:            | :clock10:      |
| SuSE 9.3 Pro     | 2005 |                  | :ok:          | :ok:            | :clock10:      |

