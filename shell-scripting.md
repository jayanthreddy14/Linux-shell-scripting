

1. How do you declare and use variables in Shell Script?
Answer
name="John"

echo $name


Variables store values that can be reused throughout the script.

2. Difference between $* and $@?
Answer

$*

Treats all arguments as a single string.

$@

Treats each argument separately.
./script.sh a b c

echo "$*"


Output:

a b c

for i in "$@"
do
 echo $i
done


Output:

a
b
c

3. How do you write an IF condition?
Answer
if [ $num -gt 10 ]
then
   echo "Greater"
else
   echo "Smaller"
fi


Used for decision making.

4. How do you check whether a file exists?
Answer
if [ -f file.txt ]
then
   echo "File Exists"
fi


Interview answer:

"-f checks if a file exists."

5. How do you check whether a directory exists?
if [ -d /tmp ]
then
   echo "Directory exists"
fi

6. Write a loop in Shell Script.
For Loop
for i in {1..5}
do
   echo $i
done

While Loop
count=1

while [ $count -le 5 ]
do
   echo $count
   count=$((count+1))
done

7. How do you pass arguments to a script?
./script.sh dev prod


Inside script:

echo $1
echo $2


Output:

dev
prod

8. What is $?
Answer

Contains exit status of previous command.

mkdir test

echo $?

0 = Success
1 = Failure

9. What is the purpose of #!/bin/bash?
Answer
#!/bin/bash


Shebang tells Linux to execute the script using Bash.

10. How do you redirect output?
Overwrite
ls > output.txt

Append
ls >> output.txt

11. Difference between > and >>
Answer
>

Overwrites file.

>>

Appends data.

12. How do you find text inside a file?
Answer
grep "ERROR" app.log


Searches matching text.

13. How do you count lines in a file?
wc -l file.txt

14. How do you replace text inside a file?
sed -i 's/dev/prod/g' app.properties


Interview answer:

"sed is mainly used for search and replace operations."

15. Explain awk.
Example
awk '{print $1}' users.txt


Interview answer:

"awk is used for text processing and extracting columns from files."

16. What is a function in Shell Script?
greet() {
   echo "Hello"
}

greet


Function helps reuse code.

17. How do you read user input?
read name

echo $name

18. Write a script to check disk usage.
#!/bin/bash

usage=$(df -h / | awk 'NR==2 {print $5}')

echo $usage

---------
#!/bin/bash

usage=$(df -h / | awk 'NR==2 {print $5}' | sed 's/%//')

if [ $usage -gt 80 ]
then
    echo "Warning: Disk usage is above 80%"
else
    echo "Disk usage is normal: $usage%"
fi

----


Most Asked DevOps Scenario Questions
21. A log file grows beyond 20GB. What would you do?
Answer

I would implement log rotation using logrotate and archive old logs automatically.

Commands:

logrotate
gzip
tar

22. How would you monitor disk usage and send alerts?
Answer
#!/bin/bash

usage=$(df -h / | awk 'NR==2 {print $5}' | sed 's/%//')

if [ $usage -gt 80 ]
then
   echo "Disk usage exceeded"
fi

"sed is a stream editor used for text manipulation. In this script, sed 's/%//' removes the percentage symbol from the disk usage value so it can be treated as a number and compared in an if condition."

23. How would you automate backups?
Answer

Create a shell script and schedule it using cron.

crontab -e


Example:

0 2 * * * /backup.sh

24. How would you restart a service automatically when it is down?
systemctl is-active nginx


If not active:

systemctl restart nginx

25. How would you delete files older than 30 days?
find /backup -type f -mtime +30 -delete
