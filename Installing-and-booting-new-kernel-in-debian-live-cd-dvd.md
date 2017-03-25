JLIVECD updates the required files for new kernel in live cd as usual, but that's not enough for debian-installer.

There are several possibilities regarding kernel in Debian live cd/dvd:

1. Keep the base kernel and do not boot the new kernel in live session: Give `n` for initrd and kernel related prompts.
2. Keep the base kernel and boot the new kernel in live session: Give `y` for kernel related prompts. (debian-installer inside live session won't work, direct install from boot menu will be required)
3. Only keep the new kernel. This requires you to rebuild the debian-installer.

# Only keep the new kernel

## In chroot terminal:

### Get the d-i source:

```bash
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
Edit the build/config/common file ad correct the entries DEBIAN_RELEASE and USE_UDEBS_FROM.

### Build d-i:

```bash
cd build
make reallyclean
fakeroot make build_cdrom_isolinux
```
## In host terminal:

After you exit chroot, give 'y' for the following prompt:

```bash
=== Have you installed new kernel and want to boot the new kernel in live cd/dvd: (y/n)?:
```
This will update the required files for booting new kernel in the live image.

[done]