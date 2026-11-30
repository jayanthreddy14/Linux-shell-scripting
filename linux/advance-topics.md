

1. FIND (Most Asked Command)

Used to search files and directories.

Search file by name
find / -name application.properties


Explanation:

/                     → Search from root
-name                 → Search by filename
application.properties → Exact file name

Ignore case
find / -iname nginx.conf


Finds:

nginx.conf
NGINX.conf
Nginx.conf

Find all log files
find /var/log -name "*.log"

Find files larger than 500MB
find / -type f -size +500M


Breakdown:

-type f   → files only
+500M     → greater than 500MB

Find and delete old logs

Delete logs older than 30 days:

find /var/log -name "*.log" -mtime +30 -delete


Interview Scenario:

"We have 100GB logs consuming disk. How do you delete logs older than 30 days?"

Answer:

find /var/log -name "*.log" -mtime +30 -delete

Find and execute command
find . -name "*.log" -exec rm -f {} \;


Meaning:

{} = file found
\; = end execution


Equivalent to:

rm file1
rm file2
rm file3

2. GREP (Most Important Log Analysis Command)

Search text inside files.

Search error
grep ERROR application.log

Ignore case
grep -i error application.log


Matches:

ERROR
error
Error
eRRoR

Show line numbers
grep -n ERROR application.log


Output:

55: ERROR Database Connection Failed

Recursive search
grep -r ERROR /var/log


Searches entire directory tree.

Count errors
grep -c ERROR app.log


Output:

25


Means:

25 lines contain ERROR

Exclude text
grep -v INFO app.log


Shows everything except INFO.

Show 5 lines before and after
grep -A 5 -B 5 ERROR app.log


Very useful in production debugging.

Find multiple keywords
grep -E "ERROR|WARN|FATAL" app.log


Interview Question:

How do you find exceptions in application logs?

grep -i exception app.log

3. AWK (Powerful Text Processing)

Used for column extraction.

Print first column
awk '{print $1}' data.txt


Example:

File:

Tom 5000
Jerry 7000
John 9000


Command:

awk '{print $1}'


Output:

Tom
Jerry
John

Print second column
awk '{print $2}'


Output:

5000
7000
9000

Get filesystem usage
df -h | awk 'NR==2 {print $5}'


Output:

70%


Your disk script:

usage=$(df -h / | awk 'NR==2 {print $5}' | sed 's/%//')


Step-by-step:

df -h /


Output

Filesystem Size Used Avail Use%
/dev/sda1 50G 30G 20G 60%


awk:

awk 'NR==2 {print $5}'


Output

60%


sed:

sed 's/%//'


Output

60


Final value:

usage=60

4. SED (Stream Editor)

Modify text without opening file.

Replace word
sed 's/java/python/g' file.txt


Meaning:

s = substitute
java = old text
python = new text
g = all occurrences

Remove % symbol
echo "85%" | sed 's/%//'


Output:

85

Replace in original file
sed -i 's/dev/prod/g' config.properties


Interview Question

Change all occurrences of localhost to server1

sed -i 's/localhost/server1/g' app.properties

5. PS (Process Command)
Show all processes
ps -ef


Columns:

UID
PID
PPID
CMD

Search process
ps -ef | grep java


Search nginx

ps -ef | grep nginx

6. TOP

Real-time monitoring.

top


Shows:

CPU
Memory
Load Average
Running Processes


Sort by memory

Press:

Shift + M


Sort by CPU

Shift + P

7. KILL

Terminate processes.

Get PID:

ps -ef | grep java


Kill:

kill 12345


Force kill:

kill -9 12345


Interview Question:

Difference?

kill      → graceful shutdown
kill -9   → force kill

8. DF & DU

Most common production issue.

Filesystem usage
df -h


Output:

Filesystem Size Used Avail Use%

Directory usage
du -sh *


Output:

5G logs
2G backup


Largest directories

du -sh * | sort -hr


Largest files

find / -type f -exec du -h {} + | sort -rh | head -10

9. SS (Port Troubleshooting)

Modern replacement for netstat.

Check ports

ss -tulnp


Output:

8080 java
80 nginx
3306 mysql


Check port 8080

ss -tulnp | grep 8080


Which process uses port?

lsof -i :8080


Interview Question:

Application not starting on port 8080.

How to find the blocker?

lsof -i :8080


or

ss -tulnp | grep 8080

10. SYSTEMCTL

Service Management.

Status

systemctl status nginx


Start

systemctl start nginx


Stop

systemctl stop nginx


Restart

systemctl restart nginx


Enable boot startup

systemctl enable nginx


View failed services

systemctl --failed

11. JOURNALCTL

Most important for Linux troubleshooting.

Application logs

journalctl -u nginx


Live logs

journalctl -f


Equivalent of:

tail -f


Last 100 lines

journalctl -u nginx -n 100


Logs since 1 hour

journalctl --since "1 hour ago"

12. CURL

DevOps favorite.

Check website

curl https://google.com


Headers only

curl -I https://google.com


POST request

curl -X POST http://server/api


API with JSON

curl -X POST \
-H "Content-Type: application/json" \
-d '{"name":"jay"}' \
http://server/api

13. RSYNC

Used for backup and deployments.

Local sync

rsync -av source/ destination/


Remote sync

rsync -avz app.jar user@server:/opt/apps


Delete extra files

rsync -av --delete src/ dest/

14. XARGS (Advanced)

Convert output into command arguments.

Delete logs

find . -name "*.log" | xargs rm -f


Kill all java processes

ps -ef | grep java | awk '{print $2}' | xargs kill -9

15. Most Powerful One-Liners
Top CPU Consumers
ps aux --sort=-%cpu | head

Top Memory Consumers
ps aux --sort=-%mem | head

Find Huge Files
find / -type f -size +1G

Follow Error Logs
tail -f app.log | grep ERROR

Count Requests
grep -c "GET" access.log

Open Ports
ss -tulnp

Disk Usage Report
du -sh * | sort -hr

Check Server Load
uptime


Output:

load average: 0.5, 0.7, 1.0


For DevOps interviews, the deep mastery commands are:

find
grep
awk
sed
ps
top
kill
df
du
ss
lsof
curl
systemctl
journalctl
rsync
xargs

