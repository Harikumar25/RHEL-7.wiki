```
Rebuilding the initramfs (RHEL 6, 7)

It is recommended you make a backup copy of the initramfs in case the new version has an unexpected problem:

# cp /boot/initramfs-$(uname -r).img /boot/initramfs-$(uname -r).img.$(date +%m-%d-%H%M%S).bak

Now rebuild the initramfs for the current kernel version:

# dracut -f -v

If you are in a kernel version different to the initrd you are building (including if you are in Rescue Mode) you must specify the full kernel version, including architecture:

# dracut -f /boot/initramfs-2.6.32-220.7.1.el6.x86_64.img 2.6.32-220.7.1.el6.x86_64


Checking initramfs (RHEL 7)

In RHEL 7, if the initramfs for a kernel is missing, be certain that the /etc/grub2.cfg and /boot/grub2/grub.cfg includes the reference to the newly installed initramfs, or is rebuilt to include this reference.

# grep initrd /etc/grub2.cfg
    initrd16 /initramfs-3.10.0-514.6.1.el7.x86_64.img
    initrd16 /initramfs-3.10.0-514.el7.x86_64.img
    initrd16 /initramfs-0-rescue-29579289bce743ebbf3d42aa22ebd5fe.img

# grep "menuentry " /boot/grub2/grub.cfg
menuentry 'Red Hat Enterprise Linux Server (3.10.0-514.6.1.el7.x86_64) ...'
menuentry 'Red Hat Enterprise Linux Server (3.10.0-514.el7.x86_64) ... '
menuentry 'Red Hat Enterprise Linux Server (0-rescue-29579289bce743ebbf3d42aa22ebd5fe) ...'

To rebuild the /boot/grub2/grub.cfg file:

On BIOS-based machines, issue the following command as root:

# grub2-mkconfig -o /boot/grub2/grub.cfg

On UEFI-based machines, issue the following command as root:

# grub2-mkconfig -o /boot/efi/EFI/redhat/grub.cfg
```