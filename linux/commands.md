

1. Navigation Commands
pwd

Print Working Directory.

pwd


Output:

/home/jay/projects


Shows your current location.

ls

List files and directories.

ls

Common Options
ls -l


Long listing format.

ls -a


Show hidden files.

ls -lh


Human readable size.

ls -ltr


Latest modified files at bottom.

cd

Change directory.

cd /var/log


Go to specific directory.

cd ..


Move one level up.

cd ~


Go to home directory.

cd -


Go to previous directory.

2. File Management
touch

Create files.

touch test.txt

cp

Copy files.

cp file1 file2

Copy directory
cp -r source target

mv

Move or rename.

Rename:

mv old.txt new.txt


Move:

mv file.txt /tmp

rm

Delete.

rm file.txt


Delete folder:

rm -r mydir


Force delete:

rm -rf mydir


Interview Question:

Why dangerous?

Because:

rm -rf /


can delete entire filesystem.

3. Directory Commands
mkdir

Create directory.

mkdir test


Nested:

mkdir -p a/b/c

rmdir

Delete empty directory.

rmdir test

4. View File Content
cat

Show file content.

cat file.txt

less

Page by page viewing.

less logfile.log


Press:

q


to quit.

more

Older pager.

more file.txt

head

Show first lines.

head file.txt


First 20:

head -20 file.txt

tail

Last lines.

tail file.txt


Real-time logs:

tail -f app.log


Most used command for troubleshooting.

5. Search Commands
find

Search files.

find / -name test.txt

Find log files
find /var/log -name "*.log"

Find large files
find / -size +100M

locate

Fast search.

locate nginx.conf


Uses database.

which

Find executable path.

which java


Output:

/usr/bin/java

whereis

Find binary + docs.

whereis docker

6. grep Command

Most important Linux command.

Search text inside files.

grep error file.log


Ignore case:

grep -i error file.log


Line number:

grep -n error file.log


Recursive search:

grep -r ERROR /var/log


Count matches:

grep -c error file.log


Show NOT matched:

grep -v error file.log


Interview Favorite:

grep -i "exception" app.log

7. awk Command

Text processor.

Print first column:

awk '{print $1}' file.txt


Second column:

awk '{print $2}'


Example:

df -h


Output:

Filesystem Size Used Avail
/dev/sda1 50G 20G 30G


Get filesystem:

df -h | awk 'NR==2 {print $1}'


Output:

/dev/sda1

8. sed Command

Stream editor.

Replace text:

sed 's/old/new/g' file.txt


Remove percentage:

echo "85%" | sed 's/%//'


Output:

85


Exactly like the script you asked earlier.

9. Process Management
ps

Show running processes.

ps


Detailed:

ps -ef


Most common:

ps aux

top

Live process monitoring.

top


Shows:

CPU
Memory
Load
htop

Enhanced top.

htop


Better UI.

10. Kill Processes
kill

Terminate process.

kill 1234


Force kill:

kill -9 1234


SIGKILL

pkill

Kill by name.

pkill nginx

killall
killall java

11. Disk Commands
df

Filesystem usage.

df -h


Output:

Filesystem Size Used Avail

du

Directory usage.

du -sh *


Very common interview question.

Largest directories:

du -sh * | sort -hr

12. Memory Commands
free
free -h


Output:

Total
Used
Free

vmstat

System statistics.

vmstat 2

13. Networking Commands
ip

Modern networking command.

Show IP:

ip addr


Routing table:

ip route

ping

Connectivity test.

ping google.com

traceroute

Path packets take.

traceroute google.com

nslookup

DNS lookup.

nslookup google.com

dig

Advanced DNS lookup.

dig google.com

14. Port Checking
netstat

Old method.

netstat -tulnp

ss

Modern replacement.

ss -tulnp


Shows:

Port
PID
Process

Interview must-know.

15. Archive Commands
tar

Create:

tar -cvf backup.tar folder


Extract:

tar -xvf backup.tar

gzip

Compress:

gzip file.txt


Extract:

gunzip file.txt.gz

16. User Commands

Current user:

whoami


User details:

id


Create user:

useradd devops


Set password:

passwd devops

17. Permissions

View:

ls -l


Output:

-rwxr-xr-x


Meaning:

Owner   rwx
Group   r-x
Others  r-x


Change:

chmod 755 file

7=rwx
5=r-x
5=r-x


Ownership:

chown user:group file

18. Service Management

Start:

systemctl start nginx


Stop:

systemctl stop nginx


Restart:

systemctl restart nginx


Status:

systemctl status nginx


Enable at boot:

systemctl enable nginx

19. Log Analysis Commands

Service logs:

journalctl -u nginx


Live logs:

journalctl -f


Kernel logs:

dmesg

20. SSH Commands

Login

ssh user@host


Key-based:

ssh -i key.pem user@host


Copy files:

scp file.txt user@host:/tmp

21. Environment Variables

View:

env


Show:

echo $JAVA_HOME


Create:

export JAVA_HOME=/opt/java

22. Cron Jobs

Edit cron:

crontab -e


View:

crontab -l


Example:

0 2 * * * /backup.sh


Runs daily at 2 AM.

23. Advanced Commands (DevOps Favorite)
lsof

List open files.

lsof -i :8080


Shows process using port.

xargs

Pass output as arguments.

cat files.txt | xargs rm

tee

Write to screen and file.

echo hello | tee file.txt

watch

Execute repeatedly.

watch df -h


Refresh every 2 seconds.

nohup

Run process after logout.

nohup java -jar app.jar &

rsync

Best file synchronization tool.

rsync -av source destination


Remote:

rsync -avz app user@server:/data

24. Advanced Troubleshooting Commands
Top CPU processes
ps aux --sort=-%cpu | head

Top Memory processes
ps aux --sort=-%mem | head

Find huge files
find / -type f -size +1G

Current open ports
ss -tulnp

Check disk usage
du -sh *

Follow logs
tail -f application.log

Search Error logs
grep -i error app.log

Test URL
curl -I https://google.com


/dev/null  -> Discards output (black hole)

2>/dev/null -> Discards error messages

2>&1 -> Redirects error output to the same location as normal output

>/dev/null 2>&1 -> Suppress both normal output and errors
ex:
#!/bin/bash

systemctl is-active nginx >/dev/null 2>&1

if [ $? -eq 0 ]
then
    echo "Nginx is healthy"
else
    echo "Nginx is down"
fi

 ex: command > output.log 2>&1
