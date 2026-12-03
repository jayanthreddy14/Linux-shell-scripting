A shell script is a plain text file that holds a list of shell commands, one per line. Instead of typing each command at the terminal, you write them all in a file and run the file. The shell reads it top to bottom and runs each command in order, just as if you had typed them.

Every line is a normal command you already know. Why bother? You often need to run the same set of commands more than once, and typing them out each time is slow and error-prone. Put them in a script once, and run the whole thing any time with a single command.

The shape of a script
bash

#!/bin/bash
# print a friendly greeting
echo "hello, DevOps"
Three things to notice:

The first line, starting with #!, is the shebang. It tells Linux which program should run this file. #!/bin/bash says "run this with bash."
The line starting with # (any # other than the shebang) is a comment. Comments are little notes for humans reading the script. The shell ignores everything from a # to the end of that line, so a comment never runs as a command.
echo prints text to the terminal. Here it prints hello, DevOps. You will use echo a lot in the coming lessons, so just remember for now: echo writes text to the screen.
File extension is convention only
Scripts are usually named something.sh, but the .sh extension is decorative. Linux doesn't care about the extension, it cares about the shebang and whether the file is executable. You could name your script deploy (no extension) and it would work identically.

That's the whole reality: a shell script is a text file with a shebang that Linux is allowed to run.

The ways to run a script
Once executable, there is more than one way to run it. They run the same commands but differ in how Linux finds the file and which program reads it:

bash

./hello.sh             # from the current folder; needs the execute flag
bash hello.sh          # hand it to bash; execute flag NOT needed
/root/hello.sh         # full path, works from anywhere; needs the flag
hello.sh               # prints: bash: hello.sh: command not found
./hello.sh is the everyday way to run a script in the folder you are in.
bash hello.sh hands the file to bash yourself, so it reads the file even without the execute flag. Handy for a quick test.
/root/hello.sh gives the complete path, so Linux finds it no matter where you are.
hello.sh (bare name) fails, because a bare name is only searched for in the folders on PATH, and your current folder is not one of them. Tools like ls and git work by bare name because they live in folders that are on PATH, like /usr/local/bin.
The common DevOps pattern is that split: run ./script.sh while writing and testing, then copy it into a PATH folder (like /usr/local/bin/) once it is ready so anyone can call it by name.

What the "./" is actually doing
./ means "this folder, right here." So ./hello.sh means "the file hello.sh in the folder I am standing in." By naming a location, even a tiny one, you tell Linux exactly where the file is so it never searches PATH. That is why hello.sh fails but ./hello.sh works.


example;

mkdir -p /root/scripts /root/answers
cat > /root/scripts/hello.sh <<'EOF'
#!/bin/bash
echo "hello from my first script"
EOF
chmod +x /root/scripts/hello.sh
/root/scripts/hello.sh > /root/answers/hello-output.txt

-------------

Declaring and expanding variables
Lesson
Scripts often use the same value in several places: a folder path, a filename, a server address. Instead of typing it out each time (and fixing every copy when it changes), you store it once in a variable and refer to it by name. In bash the value is treated as plain text by default. Even 5 is stored as the text 5.

Creating a variable
Write the name, an =, and the value:

bash

name=alice
count=5
message="hello world"
Three rules confuse almost every beginner:

No spaces around =. name = alice fails, because bash reads the first word as a command and tries to run name. Keep it tight: name=alice.
Quote values with spaces. message=hello world breaks (bash thinks the line ends at hello). Wrap it: message="hello world".
Use lowercase names. UPPERCASE is by convention reserved for system variables like PATH and HOME. Naming your own variable PATH can overwrite the real one and break commands.
Using a variable's value
Put a $ in front of the name to get the value back out (this is called expanding it):

bash

name=alice
echo $name              # prints: alice
echo "hello, $name"     # prints: hello, alice
When you need ${name}
Use the longer ${name} form when the name touches other letters, so bash knows where it ends:

bash

file=report
echo $file_final        # prints nothing: no variable named file_final
echo ${file}_final      # prints: report_final
No declaring first
Unlike some languages, bash has no separate declare step and no types. Assign a value and the variable exists:

bash

first_name=Alice
last_name=Smith
full_name="$first_name $last_name"
echo "$full_name"       # prints: 

----------

The quoting rules
Lesson
The same variable can behave three different ways depending on how you quote it. The reason: after bash replaces $name with its value, it may chop the result into pieces wherever it finds spaces. Quotes control that second step.

The same variable, three ways
bash


name="Alice Smith"

echo $name        # prints: Alice Smith
echo "$name"      # prints: Alice Smith
echo '$name'      # prints: $name
The first two look identical here, but they are not the same:

Unquoted $name first becomes Alice Smith. Then bash sees the space in the middle and chops it into two pieces, Alice and Smith. It sends those to echo as two separate words. echo just prints whatever words it gets, with a space between each, so you see Alice Smith and everything looks fine. But behind the scenes bash handed over two words, not one. This chopping is called word splitting, and it causes most quoting bugs.
Double-quoted "$name" also becomes Alice Smith, but the quotes tell bash "keep this as one piece, do not chop it." echo gets one word, Alice Smith. This is what you want almost every time.
Single-quoted '$name' turns off expansion completely. Bash prints the literal four characters $name. Use it when you want a dollar sign to stay a dollar sign.
You cannot see the chopping in the example above because echo glues the pieces back with a space, so both lines look the same. Add extra spaces to the value and the difference shows up:

bash


name="Alice   Smith"   # three spaces in the middle

echo $name        # prints: Alice Smith     (bash chopped it, extra spaces gone)
echo "$name"      # prints: Alice   Smith   (kept as one piece, spaces stay)
Unquoted, bash chopped the value into Alice and Smith and threw the in-between spaces away. Quoted, the whole value stayed intact. Same variable, different result, and the only difference is the quotes.

The safe default: double-quote your variables
Put double quotes around every variable expansion, by default. They let the value expand but stop bash from splitting it apart.

bash


source_file="/etc/hostname"
destination="/tmp/hostname.bak"
cp "$source_file" "$destination"
Why it matters: a real example
bash


cd /tmp
filename="my report.txt"
touch "$filename"

rm $filename       # danger: deletes 'my' and 'report.txt'
rm "$filename"     # safe: removes the one file
With rm $filename, bash splits the value and hands rm two arguments, my and report.txt, deleting files you never meant. With rm "$filename" it passes the single name my report.txt. Filenames with spaces are real, so quoting here prevents real damage.

What stays special inside double quotes
Double quotes are not a total shutdown like single quotes. Inside "..." a few characters keep their meaning:

$ still triggers variable expansion.
$(...) still runs a command (next lesson).
\ still escapes the characters above.
So to get a literal dollar sign inside double quotes, escape it:

bash


price=5
echo "it costs \$$price"   # prints: it costs $5
The \$ becomes a plain $, and $price right after it expands to 5.
----------
Command substitution
Lesson
So far you have put fixed text into variables, like name="Alice". But often the value you want is not fixed. It is something a command already knows: today's date, the machine's name, how many files are in a folder. You could run the command, read the output with your eyes, and type it into the variable yourself. But that value would be stale the next day, and a script cannot read with its eyes anyway.

Command substitution solves this. It runs a command for you and drops whatever the command prints straight into a variable. No copying by hand: bash grabs the output and stores it.

The $(...) syntax
Wrap the command in $( and ):

bash


today=$(date +%Y-%m-%d)
echo "$today"           # prints: 2026-07-28

host=$(hostname)
echo "$host"            # prints your machine's name
Bash runs date +%Y-%m-%d, grabs what it prints, and stores it in today. The command runs at the moment of assignment, so today holds the date as it was then, not a live clock. Bash also trims the trailing newline for you, so you get a clean 2026-07-28.

Combining it with text
A captured value is plain text, so you can drop it into the middle of a string, mixed with your own text and other substitutions:

bash


echo "log-$(date +%Y%m%d)-$(hostname).txt"
# prints something like: log-20260728-myhost.txt
Command substitution and quoting
Last lesson's quoting rules apply. Double quotes let the substitution run; single quotes turn it off and print it literally:

bash


report="report-$(date +%Y%m%d).csv"
echo "$report"    # prints: report-20260728.csv

literal='report-$(date +%Y%m%d).csv'
echo "$literal"   # prints: report-$(date +%Y%m%d).csv
Backticks: the old way
Older scripts use backticks for the same job:

bash


today=`date +%Y-%m-%d`
They are easy to confuse with ordinary quotes and awkward to nest. Recognise them when reading old scripts, but always write $(...) yourself.

Why you will use this constantly
Grab a value from a command, store it, then use it. A large share of everyday automation is exactly this shape:

bash


file_count=$(ls /etc | wc -l)
echo "there are $file_count entries in /etc"

kernel=$(uname -r)
echo "running kernel $kernel"

---------------
if and exit codes
Lesson
When you write scripts for real work, you constantly hit decisions: if the disk is more than 80% full, send an alert, otherwise carry on; if the config file exists, use it, otherwise create a default one. if is how you write that decision in a script.

The shape of an if block
Here is the smallest if:

bash


if grep -q root /etc/passwd; then
  echo "there is a root user"
fi
Read it out loud: "if this command works, then run the line inside." Three things to notice:

It starts with if and ends with fi (that is if spelled backwards, and it just means "end of the if").
The word then comes before the commands you want to run.
The command right after if is a real command. Here it is grep, searching /etc/passwd for the word root. The -q flag just tells grep to stay quiet and not print what it finds.
What if actually checks
This is the part that surprises people, so read it slowly.

if does not check whether something is "true" or "false". It runs the command you gave it and looks at one thing: did that command succeed or fail?

You saw this back in the exit-codes topic: every command ends with a number. 0 means it succeeded, any other number means it failed. if runs the command, and:

if the command succeeded (exit code 0), it runs the then part,
if the command failed (any other code), it skips the then part.
grep succeeds when it finds a match and fails when it does not. So the block above prints its message only when root is actually in the file.

Adding else and elif
To do something when the command fails, add an else:

bash


if grep -q root /etc/passwd; then
  echo "found a root user"
else
  echo "no root user"
fi
# prints: found a root user
And to check a second command when the first one fails, add elif ("else if") in the middle:

bash


if grep -q alice /etc/passwd; then
  echo "alice is here"
elif grep -q root /etc/passwd; then
  echo "no alice, but root is here"
else
  echo "neither one"
fi
else and elif are optional. Plenty of scripts use a plain if ... then ... fi with nothing after it.

Right now the only condition you can check is "did a command succeed?". The next lesson shows how to check values instead, like whether two words are equal or whether a file exists.

------------
The test command and [
Lesson
Last lesson, if ran a command like grep and checked whether it succeeded. But most of the time you do not want to run a program, you want to compare values: is this number bigger than that one, are these two words the same, does this file exist?

There is a command built for exactly that, and its name is test.

test checks a condition and reports success or fail
test takes a condition, checks it, and (just like every command) ends with an exit code: 0 if the condition holds, 1 if it does not. It prints nothing.

bash


test 5 -gt 3        # is 5 greater than 3?
echo $?             # prints: 0  (yes, so it succeeded)

test 5 -gt 30       # is 5 greater than 30?
echo $?             # prints: 1  (no, so it failed)
-gt means "greater than" (you will meet the full set of these in the next lesson). For now just notice the pattern: test turns a comparison into a success-or-fail exit code.

And success-or-fail is exactly what if reads. So you drop test straight after if:

bash


if test "$USER" = "root"; then
  echo "hi root"
fi
Here = checks whether two strings are equal. If the value of $USER is root, test succeeds and the message prints.

The [ shorthand
Writing test in full gets tiring, so bash gives it a second name: a single square bracket, [. It is the very same command, just spelled differently. When you use [, you finish the condition with a closing ]:

bash


if [ "$USER" = "root" ]; then
  echo "hi root"
fi
# prints: hi root  (when you are logged in as root)
Read [ ... ] as "test whether ...". These two lines do exactly the same thing:

bash


if test "$USER" = "root"; then ...
if [ "$USER" = "root" ]; then ...
You will see [ far more often than test in real scripts, so the rest of these lessons use it.

Two rules that trip up every beginner
Because [ is really a command, it is fussy about spaces:

Put a space around everything. A space after [, a space before ], and a space around the =. ["$USER"="root"] fails because bash cannot tell where the command and its arguments begin and end.
Never forget the closing ]. Leave it off and you get [: missing ']'.
So the safe habit is: [ space, condit

--------

Comparing strings, numbers, and files
Lesson
Now that you can write [ ... ], here are the conditions you will actually put inside it. They come in three groups: comparing text, comparing numbers, and checking files. Skim them now and come back when you need a specific one.

Comparing strings (text)
= equal, != not equal
-z the string is empty, -n the string is not empty
bash


answer=""
if [ -z "$answer" ]; then
  echo "you didn't answer"
fi
# prints: you didn't answer
Comparing numbers
Numbers do not use =, <, or >. They use two-letter codes:

-eq equal, -ne not equal
-lt less than, -le less than or equal
-gt greater than, -ge greater than or equal
bash


age=20
if [ "$age" -ge 18 ]; then
  echo "adult"
fi
# prints: adult
Why not just > for numbers? Because > already means "send output to a file". Writing [ 5 > 3 ] would not compare anything, it would quietly create a file named 3. The two-letter codes avoid that trap.

Checking files
-e the file exists
-f it is a regular file, -d it is a directory
-r readable, -w writable, -x executable
bash


if [ -f /etc/hostname ]; then
  echo "the hostname file is here"
fi
# prints: the hostname file is here
Always quote your variables
You may have noticed every example wraps its variable in double quotes, like "$age" and "$answer". That is not for looks, it prevents a crash.

Remember that bash replaces $name with its value before [ runs. If the value is empty and you did not quote it, the value simply disappears:

bash


name=""
if [ $name = "alice" ]; then    # WRONG: no quotes
  echo "hi alice"
fi
# prints: bash: [: =: unary operator expected
After bash swaps in the empty value, [ sees [ = "alice" ], with nothing on the left of =, and errors out. Quote the variable and the empty value stays put as an empty string:

bash


name=""
if [ "$name" = "alice" ]; then    # correct
  echo "hi alice"
fi
# prints nothing, and no error
The rule is simple: always double-quote variables inside [ ]. The next lesson shows a newer form, [[ ]], that removes this class of bug for good.

-----------------

The [[ ]] alternative
Lesson
[ ] works but has sharp edges: forget to quote a variable and your script crashes. Bash ships a newer version, [[ ]] (two brackets), that does everything [ ] does, avoids most crashes, and adds a few tricks. In a bash script today, this is the one to reach for.

It looks almost the same
Swap single brackets for double and you are basically done:

bash

if [[ "$USER" == "root" ]]; then
  echo "hi root"
fi
# prints: hi root
Same spacing, same if ... then ... fi shape. == is the usual string-equality operator here (a single = works too). [[ ]] behaves better because it is a bash keyword, not a plain command, so bash can handle it more carefully.

Why it is safer: empty variables
Recall the crash from last lesson - an empty variable breaks [ ]. [[ ]] handles it fine:

bash

name=""
[ $name = "alice" ]      # prints: bash: [: =: unary operator expected
[[ $name == "alice" ]]   # no error, quietly false
Inside [[ ]], an empty variable stays as one empty piece instead of vanishing, so the comparison is still well formed. Quoting is still good style, but a forgotten quote is far less likely to crash.

It can match patterns
On the right of == you can use a glob pattern instead of an exact string, the same * and ? wildcards you know from filenames:

bash

filename="app.log"
if [[ "$filename" == *.log ]]; then
  echo "it's a log file"
fi
# prints: it's a log file
Leave the right side unquoted: quoting *.log would turn it back into a literal string.

For heavier matching, =~ runs a regular expression:

bash

version="v1.2"
if [[ "$version" =~ ^v[0-9]+\.[0-9]+ ]]; then
  echo "looks like a version tag"
fi
# prints: looks like a version tag
That regex means "a v, then digits, a dot, then digits". Regex is a big topic; treat this as a taste of what =~ can do.

It can combine conditions
Join conditions with && (and) and || (or):

bash

file="/etc/hostname"
if [[ -f "$file" && -r "$file" ]]; then
  echo "the file exists and I can read it"
fi
# prints: the file exists and I can read it
The old [ ] needed awkward -a/-o flags with surprising edge cases; [[ ]] uses the && and || you already know.

When to still use [ ]
Portability. [[ ]] is a bash feature. Minimal systems run scripts under a plainer shell like /bin/sh (often dash), where [[ ]] errors out:

If your script starts with #!/bin/bash, use [[ ]].
If it must run under #!/bin/sh, stick to [ ].
Almost everything here begins with #!/bin/bash, so [[ ]] is your default.

A note on numbers: (( ))
For numbers, (( ... )) reads the most naturally. Use ordinary math symbols and skip the $ on variable names:

bash

count=15
if (( count > 10 )); then
  echo "more than ten"
fi
# prints: more than ten
Compare [ "$count" -gt 10 ]: (( count > 10 )) is shorter and looks like school math. Use (( )) for pure numbers, [[ ]] for the rest.

--------------------

for loops
Lesson
Say you have five servers to ping, or a folder of .log files to compress. You do not want to write the same command five times. A for loop lets you describe the work once and run it for each item in a list, one after another.

The basic shape
bash

for user in alice bob charlie; do
  echo "hello, $user"
done
This prints:


hello, alice
hello, bob
hello, charlie
for user in alice bob charlie takes each word after in, one at a time, and stores it in the variable user. do starts the body that repeats, done ends it. On each pass user holds the next word; when the list runs out, the loop stops.

user is just a name you picked. Read it back with $user.
Words after in are split on spaces, so this is three items.
The ; before do lets them share a line. Put do on its own line and you can drop the ;.
Looping over files with a glob
A glob like *.log expands into all matching filenames before the command runs, which pairs perfectly with for. Seed a couple of files first:

bash

mkdir -p /tmp/logs
echo "first" > /tmp/logs/app.log
echo "second" > /tmp/logs/db.log

for file in /tmp/logs/*.log; do
  echo "found: $file"
done
This prints:


found: /tmp/logs/app.log
found: /tmp/logs/db.log
The shell hands you each filename as a single item, so there are no word-splitting headaches even if a name contained a space.

Looping over a script's arguments
"$@" holds all the arguments passed to a script. Loop over it to handle each one:

bash

for arg in "$@"; do
  echo "processing $arg"
done
Run as ./myscript.sh one two three, this prints processing one, processing two, processing three. Always keep the double quotes: quoted, "$@" keeps each argument separate even when it contains spaces.

Counting with a range
When you just want to repeat something a fixed number of times, brace expansion gives you a numeric range:

bash

for i in {1..5}; do
  echo "step $i"
done
This prints step 1 through step 5. The shell turns {1..5} into 1 2 3 4 5 before the loop runs. Letters work too: {a..e} becomes a b c d e.

The C-style loop
Bash also offers a counting form like the loops in C or Java, with a start value, a condition, and a step inside (( )):

bash

for (( i=0; i<5; i++ )); do
  echo "step $i"
done
This prints step 0 through step 4. It starts at i=0, checks i<5 before each pass, then does i++. Inside (( )) you write plain math: no $ in front of variables. Reach for this when you need a start other than 1, want to count in steps, or compute the range from another variable.

Looping over command output, with care
You can loop over a command's output with $(...), but with a catch:

bash

for word in $(ls /etc); do
  echo "entry: $word"
done
The shell splits that output on all whitespace, so any name containing a space would be broken into two items. For lines of a file or command, use while read (next lesson), which keeps each line whole. Use for for fixed lists, globs, arguments, and ranges.

----------

while, until, break, and continue
Lesson
A for loop is perfect when you already know the list. But sometimes you just want to keep going as long as a condition holds and stop the moment it changes. That is what while and until are for:

while runs its body as long as a command keeps succeeding.
until runs its body as long as a command keeps failing, and stops once it finally succeeds.
Both build on exit status: 0 means success, anything else failure.

while
A while loop checks a condition, runs the body if it is true, then checks again, stopping once it is false:

bash

count=1
while (( count <= 5 )); do
  echo "step $count"
  (( count++ ))
done
This prints step 1 through step 5. (( count <= 5 )) is bash arithmetic asking "is count at most 5?" Without the (( count++ )) line, count would stay at 1 forever. That is the golden rule of while: something in the body must eventually make the condition false, or the loop never ends.

until
until is the opposite: it runs while the condition is false and stops once it becomes true, which is handy for waiting on something. This version seeds a file after a moment so the loop finishes:

bash

( sleep 4; touch /tmp/ready ) &

until [ -f /tmp/ready ]; do
  echo "waiting for /tmp/ready to appear..."
  sleep 1
done
echo "/tmp/ready is here"
The background job creates the file after four seconds. Meanwhile the loop keeps checking [ -f /tmp/ready ] ("does this file exist?"), printing and sleeping while it is missing. Once it appears, the test succeeds and the loop stops with /tmp/ready is here.

Infinite loops on purpose
Sometimes you want a loop that never ends on its own, like a script that polls for work every minute:

bash

while true; do
  echo "checking for work..."
  sleep 60
done
true always succeeds, so the condition is always met. Stop it with Ctrl+C in your terminal, or with break from inside a script.

continue: skip to the next pass
continue abandons the rest of the current pass and jumps to the next item without leaving the loop. Here we skip files we can't read:

bash

mkdir -p /tmp/logs
echo "hello" > /tmp/logs/a.log
echo "world" > /tmp/logs/b.log
chmod 000 /tmp/logs/b.log

for file in /tmp/logs/*.log; do
  if [ ! -r "$file" ]; then
    continue
  fi
  echo "reading: $file"
done
This prints:


reading: /tmp/logs/a.log
[ ! -r "$file" ] asks "is this file NOT readable?" That is true for the locked b.log, so continue fires and it is skipped.

break: leave the loop entirely
break stops the loop completely and continues after done:

bash

for i in {1..10}; do
  if (( i > 3 )); then
    break
  fi
  echo "number $i"
done
echo "done looping"
This prints:


number 1
number 2
number 3
done looping
As soon as i passes 3, break bails out of the whole loop. Both break and continue work the same way inside for, while, and until.

Nested loops: break N and continue N
Inside nested loops, a plain break leaves only the inner loop. Add a number to jump out of more levels:

bash

break 2      # break out of two levels of loop
continue 2   # continue at the next pass of the outer loop
You won't need these often, but they are exactly right when a pair of nested loops must bail out together.

mkdir -p /root/mission /root/scripts /root/answers
printf 'root\ndaemon\nnosuchuser\n' > /root/mission/users-to-check.txt
cat > /root/scripts/check-users.sh <<'EOF'
#!/bin/bash
while IFS= read -r name; do
  if grep -q "^${name}:" /etc/passwd; then
    echo "${name}: found"
  else
    echo "${name}: not found"
  fi
done < /root/mission/users-to-check.txt
EOF
chmod +x /root/scripts/check-users.sh
/root/scripts/check-users.sh > /root/answers/users-report.txt


The loop reads each username whole (no word splitting), grep -q "^${name}:" asks whether a /etc/passwd line starts with that name and a colon, and the final redirect writes the report the checks inspect.


-------------------

Length and substrings
Lesson
Sometimes you want to know how long a value is, or pull out just a piece of it. Bash builds both directly into parameter expansion, so you can measure and slice a string without piping it through wc, cut, or awk.

Length with ${#var}
Put a # right after the opening brace, and bash gives you the number of characters, spaces included:

bash

name="alice"
echo "${#name}"        # prints: 5

empty=""
echo "${#empty}"       # prints: 0

greeting="hi there"
echo "${#greeting}"    # prints: 8   (2 + 1 space + 5)
A common use is checking a minimum length. The (( ... )) below is bash's way of comparing numbers (covered properly in a later lesson); read it as "if the length is less than 8":

bash

password="hunter2"
if (( ${#password} < 8 )); then
  echo "password too short"    # prints: password too short   (it is 7 characters)
fi
Substrings with ${var:offset:length}
Give bash where to start and how many characters to take. Counting starts at 0, not 1: the first character is at position 0, the second at position 1, and so on.

bash

text="Hello, DevOps World"
#      position 0 is 'H', position 7 is 'D'
echo "${text:0:5}"     # prints: Hello    (start at 0, take 5 characters)
echo "${text:7:6}"     # prints: DevOps   (start at 7, take 6 characters)
Leave off the length and bash takes everything from that position to the end:

bash

echo "${text:7}"       # prints: DevOps World   (from position 7 to the end)
A negative offset counts backwards from the end. One catch: put a space before the minus sign, or bash reads ${text:-5} as the default-value operator from the previous lesson:

bash

echo "${text: -5}"     # prints: World   (last 5 characters - note the space)
A real use is shortening a git commit hash to its first 7 characters:

bash

git_sha="1a2b3c4d5e6f7g8h9i0j"
echo "${git_sha:0:7}"  # prints: 1a2b3c4   (the short commit hash)
You can slice any fixed-format string this way - dates, IDs, codes - without an external tool.

---------------------

Positional arguments
Lesson
You have already used arguments, maybe without knowing the word for them. When you run ls /home, the /home part is an argument: it tells ls which folder to list. The command is ls, and the extra word after it is the argument telling it what to work on.

bash

ls /home          # ls is the command, /home is the argument
cat notes.txt     # cat is the command, notes.txt is the argument
Scripts work the same way. If you write a backup script, someone can run it and pass the folder to back up as an argument:

bash

backup.sh /home/data     # /home/data is the argument
So the question is: inside the script, how do you get hold of that /home/data? Bash hands it to you in a ready-made variable. In fact it puts every argument into its own variable, one per position:

$1 is the first argument,
$2 is the second,
$3 is the third, and so on.
That is why they are called positional: the number matches the position you typed. You do not create these variables yourself. Bash fills them in fresh every time the script runs, so whatever the user types after the script name lands in $1, $2, $3.

Your first script that reads arguments
The cat > file <<'EOF' ... EOF block below writes everything between the two EOF markers into the file.

bash

cat > /root/greet.sh <<'EOF'
#!/bin/bash
echo "first argument:  $1"
echo "second argument: $2"
echo "third argument:  $3"
EOF
Now make it executable and run it with three arguments:

bash

chmod +x /root/greet.sh
/root/greet.sh alice bob charlie

first argument:  alice
second argument: bob
third argument:  charlie
The three words you typed landed in $1, $2, $3 in order. Pass fewer arguments and the missing ones are simply empty:

bash

/root/greet.sh alice

first argument:  alice
second argument:
third argument:
Bash never complains about missing arguments; checking is your job.

Special variables that come with arguments
Bash also gives you a few built-ins describing the arguments as a whole:

$0 is the script's own name (with the path you typed), not one of your arguments. Handy in messages like echo "usage: $0 ...".
$# is the count of arguments, not counting $0. Check this to make sure the user gave you enough input.
$@ is every argument, in order: the easy way to say "all of them."
bash

cat > /root/info.sh <<'EOF'
#!/bin/bash
echo "script name: $0"
echo "how many:    $#"
echo "all of them: $@"
EOF
Make it executable and run it with three arguments:

bash

chmod +x /root/info.sh
/root/info.sh apple banana cherry

script name: /root/info.sh
how many:    3
all of them: apple banana cherry
One trap: $1 through $9 work as expected, but $10 reads as $1 followed by a literal 0. For the tenth argument on, use braces: ${10}, ${11}.

Looping over every argument
To handle each argument one at a time, use a for loop over "$@":

bash

cat > /root/listfiles.sh <<'EOF'
#!/bin/bash
for arg in "$@"; do
  echo "processing $arg"
done
EOF
Make it executable and run it with three arguments:

bash

chmod +x /root/listfiles.sh
/root/listfiles.sh report.txt data.csv notes.md

processing report.txt
processing data.csv
processing notes.md
Always write "$@" with quotes
Bash has two ways to say "all the arguments," $@ and $*, and they differ the moment an argument contains a space:

bash

cat > /root/showargs.sh <<'EOF'
#!/bin/bash
echo 'with "$@":'; for f in "$@"; do echo "[$f]"; done
echo 'with "$*":'; for f in "$*"; do echo "[$f]"; done
EOF
Make it executable and run it, passing an argument that has a space in it:

bash

chmod +x /root/showargs.sh
/root/showargs.sh "monthly report.pdf" backup.tgz

with "$@":
[monthly report.pdf]
[backup.tgz]
with "$*":
[monthly report.pdf backup.tgz]
With "$@" each argument stays separate and spaces are preserved; with "$*" everything mashes into one string. The rule: whenever you mean "all the arguments," write "$@" with the double quotes.

shift: dropping the first argument
Sometimes the first argument names an action (deploy, rollback) and the rest is data for it. shift throws away $1 and slides every other argument down: $2 becomes $1, and $# drops by one.

bash

cat > /root/action.sh <<'EOF'
#!/bin/bash
echo "the action is: $1"
shift
echo "remaining arguments: $@"
EOF
Make it executable and run it with an action followed by three servers:

bash

chmod +x /root/action.sh
/root/action.sh deploy server1 server2 server3

the action is: deploy
remaining arguments: server1 server2 serv

---------------------------------------

Defining and calling functions
Lesson
A function is a name for a group of commands, so you can run them again just by saying the name. Write the steps once, give them a name, call it as many times as you like. Fix the steps in one spot and every caller gets the fix. That is the whole point: write once, use many times.

Defining a function
Write a name, empty parentheses, then the commands in curly braces. The parentheses are always empty; they are just syntax, not a place for arguments:

bash

greet() {
  echo "hello there"
}
This prints nothing yet. Bash just remembers there is a function called greet. The commands run later, when you call it.

Bash is picky about spaces around the braces: { needs a space or newline after it, and the last command needs a ; or newline before }. The multi-line form above is easiest to get right. On one line you must add the separators yourself:

bash

greet() { echo "hi" }    # WRONG: no ; before the }
greet() { echo "hi"; }   # correct: the ; ends the command
A missing ; before } gives syntax error: unexpected end of file.

Calling a function
Run it by writing its name, exactly like any normal command. No parentheses, no keyword:

bash

greet() {
  echo "hello there"
}

greet          # prints: hello there
greet          # prints: hello there
Passing arguments
List arguments after the name, separated by spaces, just like cp or mkdir. Inside the function you reach them through numbered variables: $1 is the first, $2 the second, and so on.

bash

greet() {
  echo "hello, $1"
}

greet alice          # prints: hello, alice
greet bob            # prints: hello, bob
Wrap an argument with spaces in quotes so bash keeps it as one piece; greet "Bob Smith" prints hello, Bob Smith, while without quotes Bob Smith splits into $1 (Bob) and $2 (Smith).

Two more special variables help when the count varies: $# is the number of arguments, and "$@" is the whole list, which you can loop over:

bash

say_all() {
  echo "got $# args"
  for arg in "$@"; do
    echo "- $arg"
  done
}

say_all one two three
# prints:
# got 3 args
# - one
# - two
# - three
Always keep "$@" in double quotes so arguments with spaces stay intact. Note that inside a function, $1, $#, and "$@" refer to the function's own arguments, not the script's.

Define before you call
Bash reads top to bottom and only knows a function after reading its definition. Calling it above the definition fails:

bash

greet          # WRONG: bash hasn't read the definition yet
greet() {
  echo "hello there"
}
That prints greet: command not found. Put the definition first:

bash

greet() {
  echo "hello there"
}
greet          # prints: hello there
The usual habit is to define all functions at the top and put the main logic below, so every function is known by the time you use it.

----------------------

Return codes vs echoed output
Lesson
In most languages return hands a value back to the caller. Bash is different, and this trips up nearly everyone: a function's return gives back only a small whole number meaning "did this succeed or fail." It cannot hand back a name or a sentence.

Bash functions have two separate channels, and keeping them straight is the whole lesson:

The exit code answers "did it work?" A number from 0 to 255, where 0 means success and anything else means failure. You set it with return. These are the same exit codes you saw with commands.
The output is any text the function prints with echo. To give back an actual value like a filename or count, you print it and the caller catches what was printed.
return is for the exit code only
return ends the function right away and sets its exit code:

bash

is_ready() {
  if [ -f /tmp/app.pid ]; then
    return 0        # success: the file is there
  else
    return 1        # failure: the file is missing
  fi
}

touch /tmp/app.pid
if is_ready; then
  echo "app is ready"
fi
# prints: app is ready
Putting if on the call works because a 0 exit code counts as "true," so the body runs. A 1 would skip it.

You often don't need return
If you never write return, a function hands back the exit code of its last command. So you can often drop return entirely:

bash

is_ready() {
  [ -f /tmp/app.pid ]     # its exit code becomes the function's
}

rm -f /tmp/app.pid
if is_ready; then
  echo "ready"
else
  echo "not ready"
fi
# prints: not ready
The test failed (the file was deleted), so the function's exit code was 1 and the else branch ran. To inspect an exit code directly, $? holds the most recent one:

bash

is_ready() { [ -f /tmp/nope ]; }

is_ready
echo "$?"    # prints: 1
Getting a real value out: echo and capture
The exit code cannot carry text like a timestamp. For that, the function prints the value with echo and the caller grabs it with $(...), the command substitution you have seen before:

bash

timestamp() {
  date +%Y%m%d-%H%M%S
}

ts=$(timestamp)
echo "backup-$ts.tgz"
# prints something like: backup-20260728-142530.tgz
$(timestamp) runs the function, catches what it printed, and hands that text to ts. This "print it, then capture it" pattern is how bash functions return real values. One warning: only printed output gets captured, so an extra echo "starting..." inside the function gets captured too and corrupts your value. When a function returns a value, print exactly that value and nothing else.

Using both channels together
Print the answer on success, and set a failure exit code when there is no answer. The caller checks the code and grabs the value in one line:

bash

find_user() {
  local name=$1
  local line
  line=$(grep "^${name}:" /etc/passwd) || return 1
  echo "$line"
}

if info=$(find_user root); then
  echo "found: $info"
else
  echo "no such user"
fi
# prints: found: root:x:0:0:root:/root:/bin/bash
grep found the line, so it was echoed into info and the exit code was success, running the if. For a missing name, grep fails, || return 1 fires, and the else branch runs. One call, both channels checked. (Capturing with $(...) holds all the output in memory, so for output that could be megabytes, have the function write to a file the caller reads instead.)

---------------
Indexed arrays
Lesson
A plain variable holds one value. But real scripts often deal with a list of things: three web servers to restart, ten files to back up, every username in a report.

With plain variables, a list gets awkward fast. You end up with separate names:

bash

server1="web-01"
server2="web-02"
server3="web-03"
Now they are not really connected. To do something to all of them you must repeat the work for each name, and adding a fourth server means editing the script in several places.

An array solves this. It holds many values under one name, and each value has a position number so you can still reach any single one:

bash

servers=("web-01" "web-02" "web-03")
One name, servers, now holds the whole list. You can loop over all of them at once, add more, or count them, without inventing a new variable each time.

This lesson covers the indexed array, where each value sits under a number (its position, called its index). A later lesson covers the kind that uses words as keys instead of numbers.

Creating an array
List the values inside parentheses, separated by spaces (no commas):

bash

fruits=(apple banana cherry)
Bash numbers them starting at zero: apple is 0, banana is 1, cherry is 2. Nothing prints; the array just exists now. If a value needs a space inside it, quote that one value:

bash

names=("Alice Smith" "Bob Jones")
names has two elements, not four, because the quotes hold each name together.

Reaching a single element
Write the name and position in square brackets, wrapped in ${...}. Counting starts at 0, and a negative number counts back from the end:

bash

fruits=(apple banana cherry)
echo "${fruits[0]}"     # prints: apple
echo "${fruits[1]}"     # prints: banana
echo "${fruits[-1]}"    # prints: cherry
The ${...} braces are required with arrays. Drop them and bash misreads you:

bash

fruits=(apple banana cherry)
echo "$fruits[1]"       # prints: apple[1]
echo "${fruits[1]}"     # prints: banana
$fruits gives element 0 (apple) and [1] sticks on as plain text. Always use the braces.

Getting every element and counting
Use @ as the index to grab all the values, and a # before the name to count them:

bash

fruits=(apple banana cherry)
echo "${fruits[@]}"     # prints: apple banana cherry
echo "${#fruits[@]}"    # prints: 3  (element count)
echo "${#fruits[0]}"    # prints: 5  (length of "apple")
Note that [@] counts slots while [0] measures the string in one slot. There is also ${fruits[*]}: the difference from [@] only shows with quotes and spaces, where "${fruits[@]}" keeps each element separate and "${fruits[*]}" glues them into one string. Reach for [@] almost every time.

Adding to an array later
Set a specific slot by number, or append to the end with +=:

bash

fruits=(apple banana cherry)
fruits[3]="date"
fruits+=(elderberry)
echo "${fruits[@]}"     # prints: apple banana cherry date elderberry
+= is the handy one when building a list as you go, since you don't have to know the next free position.

Looping over an array
A for loop over "${fruits[@]}" hands you one element at a time:

bash

fruits=(apple banana cherry)
for fruit in "${fruits[@]}"; do
  echo "processing $fruit"
done

processing apple
processing banana
processing cherry
Always double-quote the expansion. The quotes keep a value with a space (like "Alice Smith") as one item instead of splitting it in two.

Working with array contents
Lesson
Once you can create an array, the next step is shaping the data: take a slice, change an entry, turn a line of text into a list, or a list back into a line. Each example builds its own array and prints the result.

Taking a slice
Carve out a range with ${array[@]:start:count}, where start is the index to begin at and count is how many to take. Leave off count to run to the end:

bash

letters=(a b c d e f g)
echo "${letters[@]:2}"     # prints: c d e f g
echo "${letters[@]:2:3}"   # prints: c d e
echo "${letters[@]: -2}"   # prints: f g
The last line counts in from the end, and the space before the minus is required: without it bash reads :- as a different feature (a default-value expansion).

Changing and removing elements
Replace an element by assigning to its index. Remove one with unset:

bash

letters=(a b c d e f g)
letters[3]="D"
echo "${letters[@]}"       # prints: a b c D e f g
unset 'letters[3]'
echo "${letters[@]}"       # prints: a b c e f g
Quote 'letters[3]' in the unset: without quotes bash may treat [3] as a filename pattern and misfire. Also note that removing element 3 leaves a hole; the elements after it do not shift down, so what was at index 4 stays at index 4.

Listing the actual indices
After an unset the indices can have gaps, so don't assume they still run 0, 1, 2, .... Put a ! before the name to see the indices that actually exist:

bash

letters=(a b c d e f g)
unset 'letters[3]'
echo "${!letters[@]}"      # prints: 0 1 2 4 5 6
There is no 3. ${!letters[@]} gives the keys (index numbers) rather than the values, which is the safe way to loop over an array with gaps.

Turning a string into an array
Assigning an unquoted variable into parentheses splits it on spaces into elements:

bash

line="one two three"
words=($line)
echo "${words[0]}"         # prints: one
echo "${#words[@]}"        # prints: 3
This is handy but risky: it splits on any whitespace and expands filename patterns like *. For anything beyond simple, known input, use the safer tool below.

Splitting on a chosen separator
Real data often uses another separator, like a comma in a CSV line. read -a splits a line into an array, and IFS sets the separator:

bash

IFS=',' read -ra parts <<< "web,db,cache"
echo "${parts[0]}"         # prints: web
echo "${parts[2]}"         # prints: cache
echo "${#parts[@]}"        # prints: 3
IFS=',' breaks on commas, -a parts fills the array, -r keeps backslashes literal, and <<< feeds the string in. This does not expand *, so it is the reliable choice for parsing.

Joining an array into a string
To glue elements together with a separator, set IFS to it and use the [*] form, which joins on the first character of IFS:

bash

list=(alpha beta gamma)
joined=$(IFS=,; echo "${list[*]}")
echo "$joined"             # prints: alpha,beta,gamma
Running this inside $(...) is a subshell, so the change to IFS disappears when it finishes and your main script keeps its normal IFS. Setting IFS globally and forgetting to reset it is a classic source of hard-to-find bugs.

----------------------------

Arithmetic in bash
Lesson
Scripts often need a little math: count how many files you processed, work out how many megabytes are free, check if usage crossed 90%.

You might expect to just add two variables together. But bash does not work like a calculator by default. Remember that bash stores every value as text, so a variable holding 5 really holds the character 5, not the number. Try to add to it the obvious way and bash just sticks the characters side by side:

bash

count=5
echo $count+1           # prints: 5+1   (glued together, not added)
It printed 5+1 because bash never saw any math, just three characters in a row. To actually add, you have to tell bash "treat this as a calculation," and there is a special syntax for that.

The everyday form: $(( ))
Put an expression between double parentheses and bash replaces the whole thing with the result:

bash

count=5
total=$((count + 1))          # total is now 6
half=$((count / 2))           # half is now 2 (integer math, see next lesson)
mod=$((count % 3))            # mod is now 2 (remainder of 5 / 3)
power=$((count ** 2))         # power is now 25 (5 squared)
echo "$total $half $mod $power"   # prints: 6 2 2 25
Inside $(( )) you can write count without a $; bash looks it up for you. Writing $(( $count + 1 )) works too.
5 / 2 gave 2, not 2.5: bash only does whole-number math (next lesson).
% is the remainder, used to test "is this even?" ($((n % 2)) is 0 for even numbers) or "every 10th time round a loop."
Doing math in place: (( ))
The cousin (( )) (no dollar sign) runs the same arithmetic but acts on the spot instead of handing back a value. Perfect for counters:

bash

count=5
((count++))                   # add 1 to count, in place
echo "$count"                 # prints: 6
((count += 10))               # add 10 to count
echo "$count"                 # prints: 16
It also lets an if compare numbers with plain math symbols:

bash

count=150
if (( count > 100 )); then
  echo "over the limit"
fi
# prints: over the limit
Compared with the [ "$count" -gt 100 ] style, (( )) is friendlier: write > instead of -gt, no $ or quotes needed.

The operators you can use
Both $(( )) and (( )) accept a familiar set:

Arithmetic: +, -, *, /, %, and ** (power).
Assignment shorthands: +=, -=, *=, /=, %=, plus ++ and --.
Comparison: ==, !=, <, <=, >, >= (mostly inside if (( ... ))).
bash

n=20
((n -= 5))              # n is now 15
((n *= 2))              # n is now 30
((n--))                 # n is now 29
echo "$n"              # prints: 29
Watch = versus ==. A single = assigns; double == compares. Mixing them up is a classic bug:

bash

x=5
(( x == 5 )) && echo "yes, x is 5"     # prints: yes, x is 5
(( x = 99 ))                            # this ASSIGNS 99 to x
echo "$x"                               # prints: 99
The old ways: let and expr
You will meet these in other people's scripts:

bash

let "count = 5 + 1"           # older style, same as $(( ))
count=$(expr 5 + 1)           # very old, runs a separate program each time
echo "$count"                 # prints: 6
Both are worse than (( )): let is easier to get wrong, and expr launches a whole program per calculation. In new scripts reach for $(( )) for a result and (( )) to change or test a variable.

-------------------

set -euo pipefail
Lesson
By default bash is dangerously forgiving: a command fails and it runs the next one anyway; you read a variable you never set and it hands you an empty string. That is a disaster in a script, which keeps marching forward on top of broken state.

set -euo pipefail is one line you put at the top of a script to close off three of these dangers at once: fail early, fail loudly, and refuse to run on top of a mistake. Here is the bug each part prevents, then the setting that fixes it.

set -e: stop the moment a command fails
bash

#!/bin/bash
cp /tmp/missing.db /root/backup.db    # this file does not exist
echo "backup complete"

cp: cannot stat '/tmp/missing.db': No such file or directory
backup complete
The copy failed, yet the script printed "backup complete" and exited with success. set -e tells bash: if any command fails (nonzero exit code), stop the whole script right there.

bash

#!/bin/bash
set -e
cp /tmp/missing.db /root/backup.db    # fails, so the script stops
echo "backup complete"                # never runs
set -u: treat unset variables as errors
bash

#!/bin/bash
target_dir="/root/project"
rm -rf "$target_di/build"    # typo: target_di, missing the r
There is no target_di, so bash expands it to empty and the command silently becomes rm -rf "/build", a completely different path. set -u treats any unset variable as an error:

bash

#!/bin/bash
set -u
target_dir="/root/project"
rm -rf "$target_di/build"

script.sh: line 4: target_di: unbound variable
The script stops before running rm and points at the exact line. When you genuinely want a variable to be allowed empty, ask for an empty default and set -u leaves it alone:

bash

optional="${OPTIONAL:-}"    # empty if OPTIONAL is unset, no error
set -o pipefail: catch failures inside a pipeline
In a pipeline, bash only reports the exit code of the last command:

bash

printf 'all systems normal\n' > /tmp/app.log
grep "ERROR" /tmp/app.log | wc -l
echo "exit code: $?"

0
exit code: 0
grep found nothing and failed (exit 1), but wc succeeded and it is last, so bash calls the whole pipeline a success. set -o pipefail changes the rule: if any command in the pipeline fails, the pipeline fails.

bash

set -o pipefail
printf 'all systems normal\n' > /tmp/app.log
grep "ERROR" /tmp/app.log | wc -l
echo "exit code: $?"

0
exit code: 1
The one line to remember
Flip all three at once, right after the shebang, on every serious script you write:

bash

#!/bin/bash
set -euo pipefail
-e stops the script when a command fails.
-u stops the script when you read an unset variable.
-o pipefail makes a pipeline fail if any part of it fails.
One quirk of set -e to know about
Some commands "fail" as a normal signal, and set -e treats that as real. The classic case is grep, which exits nonzero when it finds no matches:

bash

#!/bin/bash
set -e
count=$(grep -c "ERROR" /tmp/app.log)    # no matches, grep exits 1
echo "errors: $count"                    # never runs
"Zero errors" is a valid answer, but set -e kills the script before the echo. When you expect a nonzero exit and that is fine, add || true to accept it:

bash

count=$(grep -c "ERROR" /tmp/app.log || true)
echo "errors: $count"     

-----------------------

bash -x and set -x
Lesson
When a script misbehaves, the hard part is you cannot see what the shell is actually doing. Tracing is the window: turn it on and bash prints every command, with its variables already filled in, right before it runs. Instead of guessing what $user held, you see the real value. It is the single most useful debugging habit in shell, and it is built into bash, no extra tools needed.

Running a whole script with tracing
Run the script with bash -x instead of plain bash (-x stands for "execution trace"). Make a small script to see it for real:

bash

cat > /root/greet.sh <<'EOF'
#!/bin/bash
name=alice
greeting="hello, $name"
echo "$greeting"
EOF
Now run it with tracing turned on:

bash

bash -x /root/greet.sh
Output:


+ name=alice
+ greeting='hello, alice'
+ echo 'hello, alice'
hello, alice
Lines starting with + are the trace: each command an instant before it ran. The line without a + (hello, alice) is the script's real output. Notice greeting='hello, alice' shows the value already substituted, so you are seeing what the shell saw after expanding the variables. If $name were empty, you would spot it here immediately.

set -x inside the script
For a long script where you only care about one section, switch tracing on and off from inside using set -x (on) and set +x (off). The sign flip feels backwards but is the convention: -x turns an option on, +x turns it off.

bash

cat > /root/report.sh <<'EOF'
#!/bin/bash
echo "setting up..."

set -x                 # trace ON from here
total=$((3 + 4))
echo "total is $total"
set +x                 # trace OFF from here

echo "all done"
EOF
Run it with plain bash:

bash

bash /root/report.sh
We ran it with plain bash; the tracing comes from inside the script. Output:


setting up...
+ total=7
+ echo 'total is 7'
total is 7
+ set +x
all done
Only the middle section got traced. The lines outside the set -x / set +x block ran silent, so you zoom in on exactly the part you suspect.

Combining with -e (stop on first error)
The -e flag stops the script the moment any command fails. Paired with -x it becomes a precise bug finder: the trace shows every command, and -e halts at the one that broke, so the last + line is your culprit. Combine them as bash -xe:

bash

cat > /root/steps.sh <<'EOF'
#!/bin/bash
echo "step one"
cp /does/not/exist /tmp/    # this command fails
echo "step two"
EOF
Run it with -xe:

bash

bash -xe /root/steps.sh
Output:


+ echo 'step one'
step one
+ cp /does/not/exist /tmp/
cp: cannot stat '/does/not/exist': No such file or directory
step two never printed: -e stopped the script at the failed cp, and the trace makes it obvious that line was the last to run.

Reading the trace output
A single + is a top-level command, about to run at the main level of your script. This is what you see most of the time.
More + signs mean deeper nesting. A line starting with ++ or +++ runs one or two levels deep inside a subshell or command substitution. Read the count as "how nested am I right now."
Lines with no + are the script's genuine output.
An empty value is the classic clue. A trace line like + user= with nothing after the = means that variable you were sure held a value is actually blank. A huge share of "why doesn't this work?" bugs come down to exactly that, and the trace shows it instantly.

echo debugging and PS4
Lesson
Full bash -x tracing shows everything, and sometimes that is too much. When you just want to peek at one thing at one moment, plain echo debugging fits: drop a print at the spot, run, read the value, move on.

The classic echo, sent to stderr
bash

cat > /root/demo.sh <<'EOF'
#!/bin/bash
user=alice
echo "DEBUG: user=$user" >&2
echo "welcome, $user"
EOF
Run it:

bash

bash /root/demo.sh
Output:


DEBUG: user=alice
welcome, alice
The important detail is >&2: it sends the message to stderr instead of stdout. A real script's stdout often gets captured or piped onward, and debug prints there would corrupt that data. Stderr keeps them on your screen but out of the output. Prove it by redirecting stdout:

bash

bash /root/demo.sh > /tmp/output.txt
Only DEBUG: user=alice prints to your screen: welcome, alice went into the file (stdout), the DEBUG: line stayed on the terminal (stderr).

Making debug output switchable
Rather than adding and deleting echo lines each time, write them once and control them with a switch: a helper function plus a variable.

bash

cat > /root/deploy.sh <<'EOF'
#!/bin/bash
DEBUG=${DEBUG:-0}

debug() {
  (( DEBUG )) && echo "DEBUG: $*" >&2
}

user=alice
debug "starting up, user=$user"
echo "deploying for $user"
EOF
DEBUG=${DEBUG:-0} defaults DEBUG to 0 (off) if unset, and debug prints only when (( DEBUG )) is nonzero. Run it normally, then flipped:

bash

bash /root/deploy.sh

deploying for alice
bash

DEBUG=1 bash /root/deploy.sh

DEBUG: starting up, user=alice
deploying for alice
The prints live in the code permanently and only speak up when you set DEBUG=1, so you never edit the script to toggle debugging.

PS4: making the full trace readable
Every bash -x trace line starts with +, which doesn't tell you where in the script you are. The prefix is the PS4 variable, and you can redesign it to print useful context. Here is one with the line number:

bash

cat > /root/trace.sh <<'EOF'
#!/bin/bash
user=alice
greeting="hi $user"
echo "$greeting"
EOF
Set the custom PS4, then run it with tracing on:

bash

export PS4='+ ${LINENO}: '
bash -x /root/trace.sh
Output:


+ 2: user=alice
+ 3: greeting='hi alice'
+ 4: echo 'hi alice'
hi alice
LINENO is a built-in holding the current line number, so every trace line now points at exactly where it came from.

For scripts that source other files (where two files can share a line number), add the file name and function name too:

bash

export PS4='+ ${BASH_SOURCE}:${LINENO}: ${FUNCNAME[0]:-main}(): '
${BASH_SOURCE}: the script file the current line came from.
${LINENO}: the line number.
${FUNCNAME[0]:-main}: the running function's name, or main if none.
A trace line then reads + /root/trace.sh:4: main(): echo 'hi alice': gold for a big script spread across files.

Dumping the whole variable state
When you want the whole picture at once, declare -p prints variables with their exact stored values:

bash

cat > /root/state.sh <<'EOF'
#!/bin/bash
user=alice
count=5
declare -p user count
EOF
Run it:

bash

bash /root/state.sh
Output:


declare -- user="alice"
declare -- count="5"
Naming variables shows just those; with no names it dumps every shell variable. The definitive answer to "is this really what I think it is?"

