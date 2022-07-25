## Add CentOS Signing Keys

 - Key Fingerprint: `6341 AB27 53D7 8A78 A7C2  7BB1 24C6 A8A7 F4A8 0EB5`
 - Key Download URL: https://centos.org/keys/RPM-GPG-KEY-CentOS-7

## Download the Raspberry Pi Disk Image

 - Begin here: https://www.centos.org/download/
 - For Raspberry Pi 3 and above, use `aarch64`
 - Choose a mirror.
 - Example mirror download directory link: https://mirrors.xtom.com/centos-altarch/7.9.2009/isos/aarch64/images/
 - Download the `CentOS-Userland-7-aarch64-RaspberryPI-Minimal-4-2009-sda.raw.xz` compressed disk image.
 - Download sha256sums.txt and sha256sums.asc
 - Verify the signature: `gpg --verify sha256sums.txt.asc`
 - Check the digests: `sha256sum -c sha256sums.asc`
 - Uncompress the image: `unxz CentOS-Userland-7-aarch64-RaspberryPI-Minimal-4-2009-sda.raw.xz`

## Flash the Image

 - Determine the drive carefully, and write it to the device and not to a partition, e.g. to `/dev/sdc` and not `/dev/sdc1`.
 - Become root and use `pv` to flash with a progress bar: `pv < *.sda.raw > /dev/sdX`

## Boot It

You know what this means.

## Connect

Shell to the machine's IP address using `root` as a username and `centos` as a password, and begin provisioning.

## Setup New User

 - Create user and home: `useradd -m -c 'Naftuli Kay' naftuli`
 - As root, set a user password: `passwd naftuli`
 - As root, allow `naftuli` to use sudo, `visudo -f /etc/sudoers.d/00-naftuli`
   - With password: `naftuli ALL=(ALL) ALL`
   - Without password: `naftuli ALL=(ALL) NOPASSWD:ALL`
 - Become the user: `sudo -iu naftuli`
 - Download my GPG key: `curl -sSL https://secops.naftuli.wtf/pgp/7D8DCC66.asc | gpg --import`
 - Download SSH keys:
   - `curl -sSL -o authorized_keys https://secops.naftuli.wtf/ssh/keys`
   - `curl -sSL -o authorized_keys.asc https://secops.naftuli.wtf/ssh/keys.asc`
 - Verify signature: `gpg --verify authorized_keys{.asc,}`
 - Setup SSH key access:
   - `install -d -m 0700 -o naftuli -g naftuli ~/.ssh`
   - `install -m 0600 -o naftuli -g naftuli authorized_keys ~/.ssh/`
 - Test SSH access: `ssh naftuli@IPADDR`

Provided that you have done all of the following, disable the root account:

 - Disable it by setting the shell and by locking the account password: `usermod -s /sbin/nologin -L root`
 - Edit `/etc/ssh/sshd_config` and:
   - set `PermitRootLogin no`
   - set `PasswordAuthentication no`
 - Restart SSH `systemctl restart sshd.service`

## Set Hostname

 - Easy as `hostnamectl set-hostname motherbrain.home.naftuli.wtf`

## Resize the Root Filesystem

You're gonna need to resize that my dude.

In my case, the device is `/dev/mmcblk0`, the root partition is `/dev/mmcblk0p3`.

 - `growpart /dev/mmcblk0 3`
 - `resize2fs /dev/mmcblk0p3`

Reboot.