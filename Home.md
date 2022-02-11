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

## GPU Selection

While choosing a CPU can be done largely independent of the operating system in use, graphics selection relies more on what drivers operating sytems bundled at the time.

| GPU                                      | Mfgd | W95       | RH 5.0    | W98       | TL 6.0    | W2K       | ML 8.1 | Fedora 1 | SuSE 9.3 |
|------------------------------------------|:----:|:---------:|:---------:|:---------:|:---------:|:---------:|:------:|:--------:|:--------:|
| OS Release Year                          |      | 1995      | 1997      | 1998      | 2000      | 2000      | 2001   |   2003   |   2005   |
| cirrus-vga<br>(GD-5446)                  | 1996 | :ok:      | :shit:    | :ok:      | :shit:    | :ok:      | :ok:   |
| ati-vga,model=rage128p<br>(Rage 128 Pro) | 1999 | :clock10: | :clock10: | :clock10: | :x:       | :x:       | :x:    | :shit:   | :ok:     |
| ati-vga,model=rv100<br>(Radeon 7000)     | 2001 | :clock10: | :clock10: | :clock10: | :clock10: | :clock10: | :x:    | :shit:   | :ok:     |
| VGA (vesa)                               |  N/A | :x:       | :x:       | :x:       | :x:       | :x:       | :x:    | :ok:     | :ok:     |

:x: = No drivers / does not work at all
:clock10: = OS was released before the card was even available
:shit: = Card supported but emulation flawed
:ok: = Fully works.

