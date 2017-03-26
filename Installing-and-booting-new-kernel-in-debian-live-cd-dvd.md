**This doc is incomplete, please visit at a later time**

JLIVECD updates the required files for new kernel in live cd as usual, but that's not enough for debian-installer.

There are several possibilities regarding kernel in Debian live cd/dvd:

1. Keep the base kernel and do not boot the new kernel in live session: Give `n` for initrd and kernel related prompts.
2. Keep the base kernel and boot the new kernel in live session: Give `y` for kernel related prompts. (debian-installer inside live session won't work, direct install from boot menu will be required)
3. Only keep the new kernel. This requires you to rebuild the debian-installer.

# Only keep the new kernel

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

### Build d-i:

```bash
cd build
make reallyclean
fakeroot make build_cdrom_isolinux
```
Now copy the contents of `edit/mydir/debian-installer/build/dest/cdrom` to `extracted/install`

```bash
#These commands should be run in a host terminal not chroot.
cd ~/mylivedir #change to your project dir path
cp -r edit/mydir/debian-installer/build/dest/cdrom/* extracted/install
```

## After exiting chroot:

Give `y` to kernel prompt:

```bash
=== Have you installed new kernel and want to boot the new kernel in live cd/dvd: (y/n)?:
```
This will update the required files for booting new kernel in the live image.

[done]