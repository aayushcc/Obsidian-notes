# How to fix the corrupted EFI partition

** Please use reading mode for copying commands **

1. Currently the partition table might say there are linux boot images with their file sizes but when you inspect, they have 0 bytes.
	
	 To inspect run -> fsck.fat -n /dev/nvme0n1p1
	 
	Example:
	--- 
	/vmlinuz-linux
	Contains a free cluster (28). Assuming EOF.
	
	File size is 1894849849something bytes.
	Cluster chain length is 0 bytes.
	Truncating file to 0 bytes.
	---
	
	We assume the partition of EFI is nvme0n1p1 (mine is for this setup I currently have)
	
	In the live usb:
	- findmnt /dev/nvme0n1p1 -> checks if that partition is mounted
	- if it is, unmount using -> umount /dev/nvme0n1p1 (need to run bcz kernel caches the mounted stuff, may undo the changes/fixes)
	- to fix it run -> fsck.fat -r -v /dev/nvme0n1p1

2. Now we mount our partition we want to fix (in ma case btrfs filesystem ->arch, ntfs -> widows)
	1. To check filesystem of partitions run: lsblk -f, mine is nvme0n1p2
	2. Mount the top level of btrfs:
		1. mkdir -p /mnt/btrfs-top
		2. mount -o ro,subvolid=5 /dev/nvme0n1p2 /mnt/btrfs-top
			(-o->we using options, ro->read only, rw->read write both)
		3. find /mnt/btrfs-top -maxdepth 5 -path '\*/etc/fstab' -print 
			1. This will give us where the fstab file is and what our root directory is
			2. ![[Pasted image 20261204094848.png]]
			3. Note the root directory in a copy
			4. Now inspect the fsab file using cat $Root/etc/fstab
			5. My current fstab file:
				![[Pasted image 20261204095427.png]]
			6. From the image above, yes we repeatedly mount nvme0n1p2 to the needed directories and also p1. However, 
				1. They need to be mounted from top to bottom hierarchy (root to leaves)-P1 should be mounter after after p2->/, not necessarily right after tho
				2. They need to be mounted using separate mount points.
3. Unmount everything using commands given above: umount /dev/nvme0n1p2
4. The following steps are specifically for my configuration
	1. ![[Pasted image 20261204102141.png]]
	2. Now make the directories on the right (ignore the already mounted)
	3. Mount in the asked order, use "-o rw" for read-write access which is needed
		1. mount -o subvol=@,rw /dev/nvme0n1p2 /mnt/arch
		2. mount -o rw,subvol=@home /dev/nvme0n1p2 /mnt/arch/home
		3. mount -o rw,subvol=@log /dev/nvme0n1p2 /mnt/arch/var/log
		4. mount -o rw,subvol=@pkg /dev/nvme0n1p2 /mnt/arch/var/cache/pacman/pkg
		5. mount /dev/nvme0n1p1 /mnt/arch/boot
	4. Verify using:
		findmnt -R /mnt/arch
			You should see five mounts:
			
		- `/mnt/arch` — Btrfs root (`@`)
		    
		- `/mnt/arch/home` — Btrfs home (`@home`)
		    
		- `/mnt/arch/var/log` — Btrfs logs (`@log`)
		    
		- `/mnt/arch/var/cache/pacman/pkg` — Btrfs package cache (`@pkg`)
		    
		- `/mnt/arch/boot` — FAT32 EFI partition
5. Now lets repair the three files namely:
	1. /boot/vmlinuz-linux
	2. /boot/initramfs-linux.img
	3. /boot/initramfs-linux-fallback.img
	4. Follow these steps:
		1. arch-chroot /mnt/arch
		2. An important check:
			1. findmnt /boot
			2. We expect: /dev/nvme0n1p1  ...  /boot
		3. pacman -Q linux
		4. pacman -Syu mkinitcpio systemd linux
		5. mkinitcpio -P
		6. Verify the files:
			1. ls -lh /boot/vmlinuz-linux
				ls -lh /boot/initramfs-linux.img
				ls -lh /boot/initramfs-linux-fallback.img
			2. All three should exist and have nonzero sizes.
		7. exit
		8. umount -R /mnt/arch
		9. umount /mnt/btrfs-top
		10. reboot