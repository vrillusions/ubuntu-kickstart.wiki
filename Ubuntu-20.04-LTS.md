## Overview

* See #4 for ticket created to add this
* Ubuntu no longer officially supports the old debian installer / kickstart files.  At least they went with [cloud init](https://cloudinit.readthedocs.io/en/latest/index.html) instead reinventing another standard.  While kickstart files should still work they shouldn't be relied on so might as well fix it now.
* Looking in to netbooting and they've also dropped even mentioning the netboot image and instead wanting everyone to use the main server installer.  A problem with this is while testing getting pxeboot working (see below) I had it get initial images and started download of iso but it failed because it ran out of room.

## Pxebooting

* Copy `ubuntu-20.04-live-server-amd64.iso` to a local server to host it on a web site.  Ideally this is on the same server as tftpd since you'll need to extract some files.
* Double check you can download the iso locally.
* Rest of this assumes you are setting up tftp server on same host that is hosting iso

```shell
apt install tftpd-hpa
mkdir /mnt/iso
mount -o loop $path_to_iso /mnt/iso
cp /mnt/iso/casper/{vmlinuz,initrd} /srv/tftp
umount /mnt/iso
rm -rf /mnt/iso
mkdir /srv/tftp/pxelinux.cfg
cat > /srv/tftp/pxelinux.cfg/default <<"_EOF_"
DEFAULT install
LABEL install
  KERNEL vmlinuz
  INITRD initrd
  APPEND ip=dhcp url=http://YOUR-INTERNAL-SERVER.example/isos/ubuntu-20.04-live-server-amd64.iso
_EOF_
cd /mnt/tftp
# looks like the directory that I wget from has all the legacy netboot files needed
# which may save time when doing installs still doing it The Suggested Way
wget http://archive.ubuntu.com/ubuntu/dists/focal/main/installer-amd64/current/legacy-images/netboot/pxelinux.0
wget http://archive.ubuntu.com/ubuntu/dists/focal/main/installer-amd64/current/legacy-images/netboot/ldlinux.c32
chown -R tftp:root /srv/tftp
find /srv/tftp -type d -exec chmod 0755 {} \;
find /srv/tftp -type f -exec chmod 0644 {} \;
```

* edit `/etc/default/tftpd-hpa`
    * at least change `TFTP_DIRECTORY` to `/srv/tftp`
    * Also made `TFTP_OPTIONS` to `--security --verbosity 5`
* run `systemctl restart tftpd-hpa` to pickup new changes

### Configuring DHCP

TBD

### Initial attempts at netbooting

* Initially had a bunch of issues till I set the right DHCP options.  Was still not successful as it complained about not enough space.  So still a work in progress

## Initial install

* Testing setup: VirtualBOX with 20gb drive and 2gb ram and 2 vcpu
* Be sure vm's network is set to bridged so you will pull a the BOOTP files needed
* on boot press `F12` and then `L` to use netboot since it doesn't appear to by default

Still WIP