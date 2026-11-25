
	aayush@Posiedon ~> ls -l
	total 4
	drwxr-xr-x 1 aayush aayush   12 Sep  7 22:34 Documents/
	drwxr-xr-x 1 aayush aayush  254 Sep 15 23:35 Downloads/
	-rwxr-xr-x 1 aayush aayush 1140 Sep  3 21:22 install-fonts.sh*
	drwxr-xr-x 1 aayush aayush   34 Sep 19 11:24 Photos/
	drwxr-xr-x 1 aayush aayush   22 Sep 10 11:37 Pictures/
	drwxr-xr-x 1 aayush aayush  210 Sep  4 20:46 sddm-astronaut-theme/
	drwxr-xr-x 1 aayush aayush  242 Sep  6 21:12 yay/

first letter tells us what is it
- d = directory
- - = file
- l = link

then the rest three are the permissions of owner, group and other classes respectively

r = read 
w = write
x = execute
"-" = permission is absent, not a separator

For a regular file, read permits access to its contents, write permits modification of its contents, and execute permits the kernel to attempt to run it as a program. Execution can still fail if the file format, interpreter line, mount options, or another security control does not allow it.

For a directory, the meanings concern directory entries:

- Read permits listing names in the directory.
- Write permits creating or removing entries, normally in combination with execute permission.
- Execute, also called search permission, permits traversing the directory and accessing entries by name.

first aayush is owner name, second aayush is the group name

![[Pasted image 20260919114021.png]]

To set this sepcific combination of permission do:
	chmod 764 sample.txt

Special permissions
![[Pasted image 20260919174411.png|389]]

- setuid: For files(program), it temporarily gets the **user identity of the file's owner** while it runs. chmod (u+s or 4)
- setgid: For files, it allows the file to run with the permissions of the group that owns the file. For directories, it ensures that new  files and subdirectories created  within that directory inherit the  group ownership of the directory. chmod (g+s or 2) dir_or_file_name
- sticky bit: Only the directory owner or the root user can delete or rename the files within the directory. use +t or 1

![[Pasted image 20260919181305.png]]
the special permission is written before all others (i think)




test