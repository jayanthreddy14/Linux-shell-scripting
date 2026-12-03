01
What is the difference between a hard link and a soft link in Linux?
Beginner
Asked at
IBM
Qentelli Solutions
Morgan Stanley
Verizon

A hard link is a second directory name for the same inode. A soft link (symlink) is a small file that stores another path and is resolved when you open it.

Creating a hard link with ln source hard adds a name. Both names share the inode number, the data blocks, and the permission bits. The file is removed only when the link count drops to zero and no process still has it open. Hard links stay on the same filesystem, and ordinary users create them for files. Directories are reserved for the filesystem’s own . and .. entries so the namespace stays a tree.

A soft link from ln -s source soft has its own inode. It stores the path string source. It may point across filesystems and may point at a directory. If the target is renamed or removed, the symlink remains and opens fail until the target exists again. Permissions checked for the content are the target’s; the symlink’s own mode is not what gates the read.

ls -li shows the shared inode and a link count above 1 for hard links, and an l type with an arrow for soft links. Use a hard link when a file needs two names and must stay valid if one name is removed. Use a soft link when the path should move, cross devices, or point at a directory.

ln file.txt hard.txt
ln -s file.txt soft.txt
ls -li file.txt hard.txt soft.txt



02
What Linux command mounts a filesystem?
Beginner
Asked at
Accion Labs

The command is mount. It attaches a filesystem to a directory called the mount point, so files on that device appear under that path.

You name the source, the type, and the directory. The directory must already exist. lsblk -f and blkid show the device and filesystem type before you mount. findmnt or mount with no arguments shows what is mounted now. Options in -o change behavior: noatime skips access-time writes, ro mounts read-only, and nofail lets boot continue if the device is missing. A command-line mount lasts until umount or a reboot. Persistent entries go in /etc/fstab, or in a systemd .mount unit, using the UUID so a renamed device does not break boot. NFS uses -t nfs and a server:/export source. If mount fails, check dmesg, confirm the filesystem is clean, and make sure nothing else has the mount point open. umount refuses a busy path; lsof or fuser shows the holder.

Interviewers also want the persistence story: mount for now, fstab or a unit for the next boot, UUID rather than a raw /dev name.

sudo mkdir -p /mnt/data
sudo mount -t ext4 UUID=abc123 /mnt/data
findmnt /mnt/data
⌨
Practice in a lab: Linux · Disks and filesystems →
03
What Unix command lists all files larger than 1 GB?
Beginner
Asked at
Akamai

Use find with -type f and -size +1G to list regular files strictly larger than 1 GiB.

On GNU find, G means gibibytes, so +1G means more than 1,073,741,824 bytes. The plus is strict: a file of exactly 1 GiB is left out. -type f keeps directories, sockets, and device nodes out of the list. Start at the filesystem you care about, add -xdev to stay on that one mount, and send permission errors to /dev/null. Paths such as other users' home directories will deny a non-root search and would otherwise bury the results.

-printf is a GNU extension that prints the size in bytes and the path. Piping that into sort -n puts the largest file last. For a human-readable view, pass the same paths to ls -lh. On a production host, search data mounts such as /var or /data so the walk stays off huge network filesystems you did not mean to scan.

find /var -xdev -type f -size +1G -printf '%s %p\n' 2>/dev/null | sort -n
A file that is still growing can cross the threshold between two runs. After log rotation, run the command again and confirm the parent directory with du -h before you delete anything. If you need decimal gigabytes instead of GiB, compare bytes explicitly, for example -size +1000000000c.