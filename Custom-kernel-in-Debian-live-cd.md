First you need to install the new kernel in your chroot and two packages namely `live-boot` and `live-config`. You can use `apt-get`, `synaptic`, `dpkg`, build from source or any means at your disposal.

JLIVECD prompts for rebuilding initrd for new kernel which is sufficient for Ubuntu and Linux Mint but not for debian. Debian-installer will throw kernel version mismatch if the version of live kernel and installer kernel doens't match. You can go about two ways to solve this problem:

1. Download an official debian-installer build matching your kernel version or
2. Rebuild the debian-installer from source for your specific kernel.

# Downloading debian-installer build
This is where debian keeps their daily builds of d-i:

[di.debian.org/daily-images](https://d-i.debian.org/daily-images/)

Navigate through the directories and find a d-i that will match your kernel. For example, right now I am upgrading my amd64 kernel to latest build, thus [amd64/daily/cdrom](https://d-i.debian.org/daily-images/amd64/daily/cdrom/) is the directory for me.

Download the normal initrd and vmlinuz and the gtk ones (total 4) and copy them to `edit/extracted/install` directory (inside project directory) in their respective places. After you close your chroot terminal, let JLIVECD rebuild initrd if not done yet for the new kernel.

# Rebuild d-i from source:

Why you ask? Well, you can modify how the installer works and remove unnecessary things that you don't need.

Follow the steps below to rebuild and integrate the new debian-installer with JLIVECD:

## In chroot:

You can do it in your host system too if it's running debian. Whatever system you use to build the d-i, we just need the following:

1. initrd (two, normal one and gtk one)
2. vmlinuz (two, normal one and gtk one)
3. updated pool directory (created by `updarp -p`)
4. updated release package info (created by `updarp`)

The `updarp` script comes with JLIVECD by default and gets installed in chroot when you start it with JLIVECD and removed when you exit the chroot.

> I have used a Ubuntu host system, thus I did it in chroot of a debian livecd.

### Get the d-i source:

```bash
cd /mydir #mydir exists by defalut in JLIVECD chroot
apt-get install git
git clone git://git.debian.org/d-i/debian-installer.git
cd debian-installer
apt-get build-dep debian-installer
```
### Install dependencies:

Now to check if dependencies are installed correctly, run

```bash
dpkg-checkbuilddeps
```
and install the dependencies if shown with `apt-get`

**You can remove these packages after you have successfully built a debian-installer image**

### Modify config

You can find the following path/directories inside *edit/mydir/debian-installer*.

#### build/config/common
Edit it like this:

1. Change `DEBIAN_RELEASE` to your target release, e.g `DEBIAN_RELEASE = stretch`, change the `DEBIAN_VERSION` property accordingly.
2. Change `USE_UDEBS_FROM` to `unstable` or your target release. Keep it `unstable` if you are going for the latest, e.g `USE_UDEBS_FROM = unstable`
3. Change `LINUX_KERNEL_ABI` to your kernel version (without the architecture part), e.g `LINUX_KERNEL_ABI = 4.9.0-2`

#### build/config/arch.cfg

Here `arch` is your architecture, for example, if it's `amd64` then the file you will be editing is `amd64.cfg`. Edit it like this:

1. Change `KERNELMAJOR` to correct version, e.g `KERNELMAJOR = 4.9` (looks like `major.minor` :D)

### Modify package lists

These list files are inside *build/pkg-lists/*.

This is where you specify which package your debian-installer will contain.  This part is very important. You need to select the correct packages, otherwise your installer will not work.

There are rules for specifying different packages for different builds, but as we are going to work with only one type of build, we can just simply ignore them and make it as easy as copy paste. Open the file named `base` and copy paste [this list](https://gist.githubusercontent.com/neurobin/debd98f2abcb497ca446026c165ffb6f/raw/5ce94579f018f7c6d8263e9c530500b705165a82/di-udeb-pkg.list) and save it.

See more details in `edit/mydir/debian-installer/build/README`.

### Build d-i:

```bash
cd build
make reallyclean
fakeroot make build_cdrom_isolinux
```
It should build two initrd and vmlinuz (normal ones and gtk ones)  in `build/dest/` directory. Copy these into `extracted/install`:

```bash
#These commands should be run in a host terminal not chroot.
cd ~/mylivedir #change to your project dir path
cp -r edit/mydir/debian-installer/build/dest/cdrom/* extracted/install
rm extracted/install/*.tar.gz extracted/install/gtk/*.tar.gz
```
### Update pool and release package info
Run the following command in chroot (inside `build` directory)

```bash
updarp -p
```
It will create a `pool` directory. Delete `extracted/pool` and copy this `pool` directory into `extracted/`.

Now, open a terminal on your project directory (the parent directory of `extracted/`) and run:

```bash
updarp -d dist -ov override-dist
```
`dist` may be any codename like `jessie`, `stretch`, and `override-dist` needs to be an actual release (not testing or unstable). It will update the release-package info for those dists (in `extracted/dists/`).

For a dist other than `testing` or `unstable` (sid), you could just do (and you should):

```bash
updarp -d stretch #where stretch is the target dist
```

## After exiting chroot:

Give `y` to rebuild initrd prompt:

```bash
*** ##### Init script & Kernel related #####
Rebuild the initrd if you have 
1. changed init scripts or kernel modules
2. installed new kernel and want to boot that kernel in the live session.

=== Rebuild initrd: (y/n)?: y
```
This will update the required files for booting new kernel in the live image.
