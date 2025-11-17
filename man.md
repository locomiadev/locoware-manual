<h1 align="center">Locoware GNU/Linux manual</h1>
<h2>I. About Locoware</h2>
Locoware GNU/Linux is a GNU/Linux distribution based only on linux kernel and GNU tools. There is no package manager, the only package manager is YOU. Made by <a href="https://locomia.xyz">Loco Mia</a>

This manual made for 0.0.1-0.0.3 versions of Locoware
<h2>II. Setting up the environment</h2>
When we will download the .7z archive of Locoware we extract it, and then we will see some files.

To successfully start Locoware (in QEMU), you need to download qemu-system-x86_64 and ovmf because Locoware is made for UEFI systems

If you use Void Linux, you can continue BUT if you have debian!!
You need to change `nqem` file to

```sh
#!/bin/sh
qemu-system-x86_64 \
  -enable-kvm \
  -cpu host \
  -m 2048 \
  -drive file=lfs.img,format=raw \
  -bios /usr/share/ovmf/OVMF.fd
```
( not tested on other systems )

Now you can successfully boot into Locoware (with `sh nqem`)

<h2>III. Post-boot</h2>
You need to enter

```
source .bashrc
```
Because it contains very important fixes for the system. Or you can make it yourself...

If you want to connect to the internet please enter

```
dhcpcd eth0
```
<h2>IV. Chrooting</h2>
If you want to chroot in Locoware to explore or change something idk

Start the `intro` file from ROOT
If you don't start it from superuser you will have problems
And after chrooting please do not forget to run `outro` also from ROOT
Because you need to unmount drives blah blah blah

Please do this..

<hr>
<p>Loco Mia (c) 2025</p>




