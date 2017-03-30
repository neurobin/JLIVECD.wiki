JLIVECD updates the required files for new kernel in live cd when desired, but that's not enough for debian-installer.

There are several possibilities regarding kernel in Debian live cd/dvd:

# Safest kernel upgrade
Keep the base kernel and do not boot the new kernel in live session: Give `n` for initrd and kernel related prompts and you are done. You won't get any kernel change in the live session but your new kernel will get installed in new installation and that's the safest result you can get without doing much work.

# Kernel upgrade for live session only
You can upgrade the kernel for live session only without doing anything with debian-installer. Just give 'y' where it asks for rebuilding initrd and **do not uninstall the old kernel** But this method has a downside: the debian installer will throw kernel mismatch error when you try to install it. But, whatever, it will still allow you to install the system. (Direct install from the boot menu may not throw any error.)

# Full kernel upgrade:
This is the most tedious of them all. You need to rebuild debian-installer `initrd` which is not so easy task like the methods mentioned above.

You need to do several things:

## In chroot:

### Get the d-i source:

```bash
cd /mydir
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

### Modify config

1. Edit the `edit/mydir/debian-installer/build/config/common` file and correct the entries `DEBIAN_RELEASE` and `USE_UDEBS_FROM`.
2. Edit the `edit/mydir/debian-installer/build/config/amd64.cfg` and correct `KERNELMAJOR` for amd64 build. Look for corresponding `.cfg` file for other architectures.
3. Edit the `edit/mydir/debian-installer/build/pkg-lists/base` file and add an entry `live-installer`

See details in `edit/mydir/debian-installer/build/README`.

**Note:** This part is very important, specially the pkg-lists. You need to select the correct packages, otherwise your installer may not work. Your installer may also not work if you use testing or unstable repository containing testing packages (you will have to investigate).

**If your installer doesn't work, then maybe you didn't include required packages in `pkg-list/*` config files (i.e `pkg-lists/base`, `pkg-lists/common` etc..)**

### Build d-i:

```bash
cd build
make reallyclean
fakeroot make build_cdrom_isolinux
```
It should build two initrd (a normal one and a gtk one) with vmlinuz in `build/dest/` directory. Copy the contents of `edit/mydir/debian-installer/build/dest/cdrom` to `extracted/install`:

```bash
#These commands should be run in a host terminal not chroot.
cd ~/mylivedir #change to your project dir path
cp -r edit/mydir/debian-installer/build/dest/cdrom/* extracted/install
```
### Update pool and release package info
Run the following command in chroot (inside `build` directory)

```bash
updarp -p
```
It will create a `pool` directory. Delete `extracted/pool` and copy this `pool` directory into `extracted/` directory.

Now, open a terminal on your project directory (the parent directory of `extracted/`) and run:

```bash
updarp -d testing -ov stretch
```
`testing` may be any codename like `jessie`, `stretch`, and `stretch` in `-ov` option needs to be a an actual release (not testing or unstable). It will create the release-package info for those dists (kept in `extracted/dists/`).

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

xxxx Cross your fingers and hope it works xxxx