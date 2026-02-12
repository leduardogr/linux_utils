================================================================================
                        LINUX COMMAND CHEATSHEET
================================================================================

FILE & DIRECTORY OPERATIONS
----------------------------
ls -la                  List all files with details
cd /path                Change directory
pwd                     Print working directory
mkdir dirname           Create directory
mkdir -p path/to/dir    Create nested directories
rm file                 Remove file
rm -rf dir              Remove directory recursively
cp source dest          Copy file
cp -r source dest       Copy directory
mv source dest          Move/rename
touch file              Create empty file
find /path -name "*.txt" Find files by name
locate filename         Quick file search (needs updatedb)
which command           Show command location

FILE VIEWING & EDITING
----------------------
cat file                Display file content
less file               View file (space=next, q=quit)
head -n 20 file         First 20 lines
tail -n 20 file         Last 20 lines
tail -f file            Follow file updates (logs)
nano file               Edit file
vi/vim file             Edit file (vi editor)
grep "pattern" file     Search in file
grep -r "pattern" dir   Recursive search

FILE PERMISSIONS
----------------
chmod 755 file          rwxr-xr-x
chmod 644 file          rw-r--r--
chmod +x file           Add execute permission
chown user:group file   Change owner
ls -l                   View permissions

PROCESS MANAGEMENT
------------------
ps aux                  List all processes
ps aux | grep name      Find process by name
top                     Interactive process viewer
htop                    Better process viewer
kill PID                Kill process by ID
kill -9 PID             Force kill
killall name            Kill by name
pkill name              Kill by name pattern
bg                      Send to background
fg                      Bring to foreground
jobs                    List background jobs
nohup command &         Run immune to hangups

SYSTEM INFO
-----------
uname -a                System info
df -h                   Disk space (human readable)
du -sh dir              Directory size
free -h                 Memory usage
uptime                  System uptime
who                     Logged in users
whoami                  Current user
hostname                Machine name
date                    Current date/time

NETWORKING
----------
ip a                    Show IP addresses
ip addr show            Show network interfaces
ifconfig                Network config (old)
ping host               Test connectivity
curl URL                Fetch URL content
wget URL                Download file
netstat -tuln           Active connections
ss -tuln                Socket statistics
traceroute host         Trace route to host
nslookup domain         DNS lookup
dig domain              DNS query

SSH & REMOTE
------------
ssh user@host           Connect to remote
ssh -p port user@host   Connect on specific port
scp file user@host:path Copy to remote
scp user@host:file .    Copy from remote
rsync -avz src dest     Sync directories

ARCHIVING & COMPRESSION
-----------------------
tar -czf file.tar.gz dir    Create compressed archive
tar -xzf file.tar.gz        Extract tar.gz
tar -xjf file.tar.bz2       Extract tar.bz2
unzip file.zip              Extract zip
zip -r file.zip dir         Create zip

PACKAGE MANAGEMENT (Debian/Ubuntu)
-----------------------------------
apt update              Update package list
apt upgrade             Upgrade packages
apt install package     Install package
apt remove package      Remove package
apt search keyword      Search packages
dpkg -i package.deb     Install .deb file
dpkg -l                 List installed packages

PACKAGE MANAGEMENT (RedHat/CentOS)
-----------------------------------
yum update              Update packages
yum install package     Install package
yum remove package      Remove package
yum search keyword      Search packages
rpm -i package.rpm      Install .rpm file
rpm -qa                 List installed packages

TEXT PROCESSING
---------------
cat file1 file2         Concatenate files
sort file               Sort lines
uniq file               Remove duplicates
wc -l file              Count lines
cut -d: -f1 file        Cut fields
sed 's/old/new/g' file  Replace text
awk '{print $1}' file   Print column
diff file1 file2        Compare files

SYSTEM CONTROL
--------------
sudo command            Run as superuser
su - user               Switch user
reboot                  Restart system
shutdown -h now         Shutdown now
systemctl start service Start service
systemctl stop service  Stop service
systemctl status service Service status
systemctl enable service Enable at boot
journalctl -xe          View system logs

DISK OPERATIONS
---------------
mount /dev/sda1 /mnt    Mount device
umount /mnt             Unmount
fdisk -l                List partitions
lsblk                   List block devices
dd if=/dev/sda of=file  Disk image

USER MANAGEMENT
---------------
adduser username        Add user
deluser username        Delete user
passwd username         Change password
usermod -aG group user  Add user to group
groups username         Show user groups

ENVIRONMENT & VARIABLES
-----------------------
echo $VAR               Print variable
export VAR=value        Set environment variable
env                     Show all variables
alias name='command'    Create alias
source file             Execute script in shell
echo $PATH              Show PATH variable

FILE SEARCHING
--------------
find / -name file       Find by name
find / -type f -size +100M  Find large files
find / -mtime -7        Files modified last 7 days
locate filename         Quick search (updatedb)

REDIRECTION & PIPES
-------------------
command > file          Redirect output (overwrite)
command >> file         Append output
command 2> file         Redirect errors
command &> file         Redirect all output
command1 | command2     Pipe output
command < file          Input from file

SHORTCUTS
---------
Ctrl+C                  Cancel command
Ctrl+Z                  Suspend process
Ctrl+D                  Exit/logout
Ctrl+L                  Clear screen
Ctrl+R                  Search command history
Ctrl+A                  Go to line start
Ctrl+E                  Go to line end
!!                      Repeat last command
!$                      Last argument of prev command
history                 Show command history

NANO EDITOR SHORTCUTS
---------------------
Ctrl+O                  Save file
Ctrl+X                  Exit
Ctrl+W                  Search
Ctrl+K                  Cut line
Ctrl+U                  Paste
Ctrl+G                  Help
Alt+U                   Undo
Alt+E                   Redo

================================================================================
