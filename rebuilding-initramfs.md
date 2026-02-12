# Rebuilding initramfs
One day, without any warning, my Linux distro just decided to not boot, telling me `/initramfs-linux.img not found`. After 2 to 3 minutes of panic, I searched on the good old Arch forum for solutions, and everything went well, but I thought it would be a good idea to write down the steps I took to fix the issue, in case it happens again.

## Booting from a live USB
The first thing I did was to boot from a live USB, which is a common way to access the files on your hard drive when your system is not booting. If you have Arch as your main OS (like me, btw) it is suggested to use the Arch live USB, since it has some useful tools that reduce the amount of work you have to do to fix your system. However, at the time I did not have an USB with me. A hero, however, lend me his USB, which had Ubuntu on it. I booted from the USB, and then I opened a terminal.

## Mounting the necessary partitions
The next step was to mount the root partition of my hard drive, which is where the initramfs image is located. To do this, I first had to find out which partition was the root partition. First, run:
```bash
sudo fdisk -l
```
This will list all the partitions on your hard drive. Look for the partition that has the Linux filesystem type, which is usually marked as `Linux` or `Linux filesystem`. In my case, it was `/dev/nvme0n1p2`. Once you have identified the root partition, you can mount it using the following command:

```bash
sudo mount /dev/nvme0n1p2 /mnt
```
EXTRA STEP: I have separate partitions for `/` and `/home`, so I also had to mount the home partition, which was `/dev/nvme0n1p3` in my case:
```bash
sudo mount /dev/nvme0n1p3 /mnt/home
```

Then, I had to mount the boot partition, which was `/dev/nvme0n1p1` in my case:
```bash
sudo mount /dev/nvme0n1p1 /mnt/boot
```

Last but not least since Ubuntu does not have the `arch-chroot` command, I had to bind the necessary directories to be able to chroot into my system:
```bash
sudo mount --bind /dev /mnt/dev
sudo mount --bind /dev/pts /mnt/dev/pts
sudo mount --bind /proc /mnt/proc
sudo mount --bind /sys /mnt/sys 
sudo mount --bind /run /mnt/run
``` 
or, with a single command:
```bash
for i in /dev /dev/pts /proc /sys /run; do sudo mount --bind $i /mnt$i; done
```
## Chrooting into the system
Now that we have all the necessary partitions mounted, we can chroot into our system. This will allow us to run commands as if we were booted into our system, which is necessary to rebuild the initramfs image. To chroot into your system, run the following command:

```bash
sudo chroot /mnt
```

## Rebuilding the initramfs image
Now that we are chrooted into our system, we can rebuild the initramfs image. The command to do this depends on the initramfs generator you are using. If you are using `mkinitcpio`, which is the default for Arch, you can run the following command:
```bash
mkinitcpio -P
```
This will rebuild the initramfs image for all installed kernels. If you are using a different initramfs generator, you will need to consult the documentation for that generator to find out how to rebuild the initramfs image.

## Rebooting the system
Once the initramfs image has been rebuilt, you can exit the chroot environment and reboot your system. To exit the chroot environment, simply run:
```bash
exit
```
Then, unmount all the partitions you mounted earlier:
```bash
sudo umount -R /mnt
```
Finally, reboot your system:
```bash
reboot
```

## That's not all, folks!
Another problem arose after I rebooted: the system told me that I had to `load the kernel first`. This was because the bootloader was not able to find the kernel image, which is usually located in the `/boot` partition. Another tour to the Arch forum, and I found out that a simple solution was to reinstall the kernel, which is what I did. To do this, I first had to chroot into my system again, and then I ran the following command:
```bash
pacman -Syu linux
```

> Note for Arch users, btw: if `pacman` tells you that he can not lock the database, simply run `rm /var/lib/pacman/db.lck` to remove the lock file, and then run the command again.

## Conclusion
After reinstalling the kernel, I rebooted my system again, and this time it booted without any issues. I was able to log in and use my system as usual. To end this, yippee.
