# Shell Scripting in Linux — From Beginner to DevOps

Shell scripting is one of the fundamental skills required for Linux administrators, cloud engineers, DevOps engineers and SREs.

Before understanding shell scripting, we need to understand how Linux executes commands, what a shell is, and how it interacts with the operating system.

All the practical examples below are designed for Ubuntu 24.04 and Bash, so you can perform them on an Ubuntu EC2 instance.

---

# 1. How does Linux work?

Linux can be understood through the following simplified architecture.

```text
                 USER
                   │
                   ▼
          Terminal / SSH Session
                   │
                   ▼
             Shell (Bash)
                   │
                   ▼
        Commands and Applications
                   │
                   ▼
              Linux Kernel
                   │
                   ▼
         CPU, RAM, Disk, Network
```

| Component | Responsibility |
|---|---|
| Hardware | CPU, memory, storage and network devices |
| Kernel | Manages hardware, processes, memory and filesystems |
| Shell | Interprets commands and coordinates their execution |
| Terminal | Provides an interface for interacting with the shell |
| User | Provides commands and instructions |

For example, when you execute:

```bash
ls -l
```

The following happens:

1. You enter the command in the terminal.
2. Bash interprets the command.
3. Bash locates the `ls` executable.
4. The executable requests filesystem information through the Linux kernel.
5. The result is displayed in your terminal.

Not every command requires a separate executable. Some commands, such as `cd`, are built directly into the shell.

---

# 2. What is a shell?

A shell is a command interpreter that allows users to interact with an operating system.

There are different shells available in Linux.

| Shell | Full name | Common usage |
|---|---|---|
| `sh` | Bourne Shell interface | Portable shell scripts |
| `bash` | Bourne Again Shell | Linux administration and automation |
| `dash` | Debian Almquist Shell | Lightweight system scripts |
| `zsh` | Z Shell | Interactive terminal usage |
| `ksh` | Korn Shell | Enterprise Unix environments |
| `fish` | Friendly Interactive Shell | User-friendly interactive experience |

For DevOps and SRE, **Bash is an excellent starting point** because it is widely available and supports extensive scripting capabilities.

### Check your configured login shell

```bash
echo "$SHELL"
```

Example output:

```text
/bin/bash
```

Check the current shell process:

```bash
ps -p $$ -o comm=
```

Check the Bash version:

```bash
bash --version
```

List available login shells:

```bash
cat /etc/shells
```

On Ubuntu, `/bin/sh` typically points to `dash`, not Bash.

```bash
ls -l /bin/sh
```

This distinction becomes important when writing scripts that use Bash-specific features.

---

# 3. What is shell scripting?

A shell script is a text file containing commands and programming logic that a shell can execute.

Suppose every morning an SRE engineer needs to check:

- Server hostname
- Current date and time
- CPU load
- Available memory
- Disk utilization
- Running services

Manually, the engineer executes:

```bash
hostname
date
uptime
free -h
df -h
systemctl --failed
```

Instead of executing these commands individually every day, we can put them inside a script.

```bash
#!/bin/bash

hostname
date
uptime
free -h
df -h
systemctl --failed
```

Now executing a single script performs all six operations.

```text
Without shell scripting:

User → Command 1
User → Command 2
User → Command 3
User → Command 4

With shell scripting:

User → Script → Command 1
              → Command 2
              → Command 3
              → Command 4
```

Shell scripting allows us to introduce variables, conditions, loops, functions, error handling and automation into this process.

---

# 4. Create your first shell script

## Step 1: Create a working directory

```bash
mkdir -p ~/shell-labs
cd ~/shell-labs
```

| Command | Explanation |
|---|---|
| `mkdir` | Creates a directory |
| `-p` | Creates parent directories if required and avoids an error if the directory exists |
| `~` | Represents the current user's home directory |
| `cd` | Changes the current working directory |

## Step 2: Create a script

```bash
nano hello.sh
```

Add the following content:

```bash
#!/bin/bash

echo "Hello World"
echo "Welcome to Linux Shell Scripting"
echo "This is my first script"
```

Save the file using `Ctrl+O`, press Enter, and exit using `Ctrl+X`.

## Step 3: Check file permissions

```bash
ls -l hello.sh
```

Example:

```text
-rw-rw-r-- 1 ubuntu ubuntu 100 Dec 15 08:00 hello.sh
```

The file does not currently have execute permission.

## Step 4: Provide execute permission

```bash
chmod u+x hello.sh
```

Here:

- `u` represents the file owner.
- `+` adds a permission.
- `x` represents execute permission.

## Step 5: Execute the script

```bash
./hello.sh
```

Output:

```text
Hello World
Welcome to Linux Shell Scripting
This is my first script
```

---

# 5. Understanding the shebang

The first line of the script is:

```bash
#!/bin/bash
```

This is called a **shebang**.

It tells Linux which interpreter should execute the script when the file is executed directly.

```text
./hello.sh
     │
     ▼
Linux reads #!/bin/bash
     │
     ▼
Starts Bash interpreter
     │
     ▼
Bash executes the script
```

Different interpreters can be specified.

| Shebang | Interpreter |
|---|---|
| `#!/bin/bash` | Bash |
| `#!/bin/sh` | System's POSIX shell |
| `#!/usr/bin/env bash` | Bash located through PATH |
| `#!/usr/bin/env python3` | Python 3 |

For our Ubuntu labs, we will use:

```bash
#!/bin/bash
```

The `.sh` extension is a naming convention. Linux does not require a shell script to have this extension.

---

# 6. Different ways to execute a shell script

There are several ways to execute the same script.

| Command | Execute permission required? | Behaviour |
|---|---|---|
| `./hello.sh` | Yes | Uses the specified interpreter |
| `bash hello.sh` | No | Explicitly executes using Bash |
| `sh hello.sh` | No | Executes using the system's `sh` interpreter |
| `source hello.sh` | No | Executes inside the current shell |
| `. hello.sh` | No | Sources the script into the current shell |

## Understanding `source`

Create a script:

```bash
nano variable-test.sh
```

```bash
#!/bin/bash

MY_NAME="Linux User"
echo "$MY_NAME"
```

Execute:

```bash
bash variable-test.sh
```

Then:

```bash
echo "$MY_NAME"
```

The variable will normally be unavailable because the script ran inside a separate Bash process.

Now execute:

```bash
source variable-test.sh
```

Then:

```bash
echo "$MY_NAME"
```

Output:

```text
Linux User
```

This happens because `source` executes commands inside the current shell rather than starting a separate shell process.

This is commonly used for environment configuration and Python virtual environment activation.

---

# 7. Comments in shell scripting

Comments are used to explain code and are not executed as commands.

```bash
#!/bin/bash

# Display the current hostname
hostname

# Display available memory
free -h

# Display disk utilization
df -h
```

Anything following an unquoted `#` that begins a shell comment is ignored by Bash.

Comments are particularly important in production scripts because other engineers need to understand why a command is being executed.

---

# 8. Variables in shell scripting

A variable is a named location used to hold a value.

## Creating variables

```bash
NAME="Sahil"
ROLE="DevOps Engineer"
EXPERIENCE=5
```

Access the variables using `$`.

```bash
echo "$NAME"
echo "$ROLE"
echo "$EXPERIENCE"
```

Output:

```text
Sahil
DevOps Engineer
5
```

### Important syntax rule

Do not put spaces around the assignment operator.

Correct:

```bash
NAME="Sahil"
```

Incorrect:

```bash
NAME = "Sahil"
```

Bash interprets the incorrect version as an attempt to execute a command called `NAME`.

## Practical example

```bash
#!/bin/bash

APPLICATION="Banking Application"
ENVIRONMENT="Production"
VERSION="1.0.0"

echo "Application: $APPLICATION"
echo "Environment: $ENVIRONMENT"
echo "Version: $VERSION"
```

Variables allow you to change configuration without rewriting every command.

## Using curly braces

```bash
FILE_NAME="application"

echo "${FILE_NAME}.log"
echo "${FILE_NAME}_backup.log"
```

Output:

```text
application.log
application_backup.log
```

Curly braces clearly define where the variable name ends.

---

# 9. Single quotes vs double quotes

This is a very important concept in Bash.

```bash
NAME="Sahil"

echo "$NAME"
echo '$NAME'
```

Output:

```text
Sahil
$NAME
```

| Quoting | Behaviour |
|---|---|
| `" "` | Allows variable and command substitution while protecting spaces |
| `' '` | Treats enclosed characters literally |
| No quotes | May perform word splitting and filename expansion |

Example:

```bash
DIRECTORY="My Documents"

mkdir "$DIRECTORY"
```

This creates one directory called `My Documents`.

Without quotes:

```bash
mkdir $DIRECTORY
```

Bash may interpret it as two arguments and create separate directories called `My` and `Documents`.

**Best practice: Quote variable expansions unless you intentionally require word splitting or another specific behaviour.**

---

# 10. Environment variables

Linux and Bash maintain variables containing information about the current environment.

```bash
echo "$HOME"
echo "$USER"
echo "$PATH"
echo "$SHELL"
echo "$PWD"
echo "$HOSTNAME"
```

| Variable | Purpose |
|---|---|
| `$HOME` | Current user's home directory |
| `$USER` | Username |
| `$PATH` | Directories searched for executable commands |
| `$SHELL` | Configured login shell |
| `$PWD` | Current working directory |
| `$HOSTNAME` | Hostname maintained by Bash |

Display exported environment variables:

```bash
printenv
```

## Understanding `export`

```bash
APPLICATION="banking-app"
export APPLICATION
```

Or:

```bash
export APPLICATION="banking-app"
```

Exporting a variable makes it available to subsequently started child processes.

### Real-world DevOps example

```bash
export AWS_DEFAULT_REGION="us-east-1"
```

AWS CLI processes started from that shell can use this environment variable when determining the default region.

Environment variables are widely used in Docker, Kubernetes, CI/CD pipelines, Terraform and cloud applications.

Avoid placing secrets directly inside scripts or printing sensitive environment variables into logs.

---

# 11. Command substitution

Command substitution allows us to execute a command and store its output in a variable.

Syntax:

```bash
VARIABLE=$(command)
```

Example:

```bash
CURRENT_DATE=$(date)
SERVER_NAME=$(hostname)
CURRENT_USER=$(whoami)

echo "Date: $CURRENT_DATE"
echo "Server: $SERVER_NAME"
echo "User: $CURRENT_USER"
```

### What happens internally?

```text
SERVER_NAME=$(hostname)
             │
             ▼
       Execute hostname
             │
             ▼
       Capture its output
             │
             ▼
       Store in SERVER_NAME
```

## Real-world example: Generate a dynamic backup filename

```bash
BACKUP_DATE=$(date +%Y-%m-%d)

echo "backup-${BACKUP_DATE}.tar.gz"
```

Output:

```text
backup-2026-12-15.tar.gz
```

### Understanding date formatting

| Format | Meaning |
|---|---|
| `%Y` | Four-digit year |
| `%m` | Month |
| `%d` | Day |
| `%H` | Hour |
| `%M` | Minute |
| `%S` | Second |

For example:

```bash
date +%Y-%m-%d_%H-%M-%S
```

This is useful for generating unique log files, reports and backup names.

---

# 12. Taking input from the user

The `read` command allows a script to accept user input.

```bash
#!/bin/bash

echo "Enter your name:"
read -r NAME

echo "Welcome, $NAME"
```

A shorter alternative:

```bash
#!/bin/bash

read -r -p "Enter your name: " NAME

echo "Welcome, $NAME"
```

| Flag | Purpose |
|---|---|
| `-r` | Prevents backslashes from being interpreted as escape characters |
| `-p` | Displays a prompt |
| `-s` | Hides typed input |
| `-t` | Specifies an input timeout |

### Accepting hidden input

```bash
read -r -s -p "Enter password: " PASSWORD
echo

echo "Password received"
unset PASSWORD
```

The password is not displayed while typing.

However, hidden input does not automatically make the password securely stored. Production automation should use an appropriate secret management system.

---

# 13. Command-line arguments

Instead of asking for input during execution, we can provide arguments when starting the script.

Create:

```bash
nano deploy.sh
```

```bash
#!/bin/bash

echo "Script name: $0"
echo "Application: $1"
echo "Environment: $2"
echo "Version: $3"
```

Execute:

```bash
bash deploy.sh banking-app production v1.0
```

Output:

```text
Script name: deploy.sh
Application: banking-app
Environment: production
Version: v1.0
```

## Special Bash variables

| Variable | Meaning |
|---|---|
| `$0` | Script name |
| `$1` | First argument |
| `$2` | Second argument |
| `$3` | Third argument |
| `$#` | Total number of arguments |
| `"$@"` | All arguments, preserving individual argument boundaries |
| `"$*"` | All arguments combined into a single string |
| `$$` | Process ID of the shell |
| `$?` | Exit status of the previous command |
| `$!` | PID of the most recent background job |

Example:

```bash
#!/bin/bash

echo "Number of arguments: $#"

for argument in "$@"; do
    echo "Argument: $argument"
done
```

Execute:

```bash
bash deploy.sh nginx production v2
```

Command-line arguments are particularly useful for scripts executed by Jenkins, GitHub Actions, cron and other automation systems.

---

# 14. Arithmetic operations

Bash supports integer arithmetic using `$(( ))`.

```bash
#!/bin/bash

A=20
B=5

echo "Addition: $((A + B))"
echo "Subtraction: $((A - B))"
echo "Multiplication: $((A * B))"
echo "Division: $((A / B))"
echo "Remainder: $((A % B))"
```

Output:

```text
Addition: 25
Subtraction: 15
Multiplication: 100
Division: 4
Remainder: 0
```

| Operator | Purpose |
|---|---|
| `+` | Addition |
| `-` | Subtraction |
| `*` | Multiplication |
| `/` | Integer division |
| `%` | Remainder |
| `**` | Exponentiation |
| `++` | Increment |
| `--` | Decrement |

### Real-world example: Disk space percentage

```bash
TOTAL=100
USED=75

PERCENTAGE=$((USED * 100 / TOTAL))

echo "Disk utilization: ${PERCENTAGE}%"
```

Bash arithmetic primarily supports integers. For floating-point calculations, tools such as `awk`, `bc` or Python are better alternatives.

---

# 15. Exit codes — How Linux determines success or failure

Every command returns an exit status when it finishes.

| Exit code | General meaning |
|---|---|
| `0` | Successful execution |
| `1` | General failure, depending on command |
| `2` | Often incorrect usage or arguments |
| `126` | Command found but could not be executed |
| `127` | Command not found |
| `130` | Commonly interrupted using Ctrl+C |

## Successful command

```bash
ls /etc
echo $?
```

Output:

```text
0
```

## Failed command

```bash
ls /directory-that-does-not-exist
echo $?
```

Example output:

```text
2
```

The exact nonzero status depends on the command.

### Why are exit codes important?

Automation tools use exit codes to determine whether an operation succeeded.

```text
Shell Script
     │
     ▼
Execute command
     │
     ▼
Check exit status
     │
     ├── 0       → Success
     │
     └── Nonzero → Failure or other command-specific condition
```

GitHub Actions, Jenkins, Ansible, Docker and Kubernetes all use exit statuses in various ways.

You can explicitly return an exit code from your script.

```bash
exit 0
```

Or:

```bash
exit 1
```

---

# 16. Conditional statements — Decision making

Conditions allow a script to make decisions based on the current system state.

## Basic `if` statement

```bash
#!/bin/bash

NUMBER=20

if [[ "$NUMBER" -gt 10 ]]; then
    echo "Number is greater than 10"
fi
```

### Understanding the syntax

```bash
if [[ condition ]]; then
    commands
fi
```

| Keyword | Purpose |
|---|---|
| `if` | Starts the condition |
| `[[ ]]` | Bash conditional expression |
| `then` | Commands to execute if true |
| `fi` | Ends the if statement |

## Numeric comparison operators

| Operator | Meaning |
|---|---|
| `-eq` | Equal |
| `-ne` | Not equal |
| `-gt` | Greater than |
| `-lt` | Less than |
| `-ge` | Greater than or equal |
| `-le` | Less than or equal |

## If-else statement

```bash
#!/bin/bash

DISK_USAGE=85

if [[ "$DISK_USAGE" -ge 80 ]]; then
    echo "WARNING: Disk usage is high"
else
    echo "Disk usage is normal"
fi
```

## If-elif-else statement

```bash
#!/bin/bash

DISK_USAGE=92

if [[ "$DISK_USAGE" -ge 90 ]]; then
    echo "CRITICAL"
elif [[ "$DISK_USAGE" -ge 80 ]]; then
    echo "WARNING"
else
    echo "HEALTHY"
fi
```

The conditions are evaluated from top to bottom.

| Disk utilization | Script result |
|---:|---|
| 50% | HEALTHY |
| 79% | HEALTHY |
| 80% | WARNING |
| 89% | WARNING |
| 90% | CRITICAL |
| 95% | CRITICAL |

This is the foundation of monitoring and automated alerting scripts.

---

# 17. String comparisons

```bash
#!/bin/bash

ENVIRONMENT="production"

if [[ "$ENVIRONMENT" == "production" ]]; then
    echo "Production environment detected"
else
    echo "Non-production environment"
fi
```

| Operator | Meaning |
|---|---|
| `==` | Strings are equal |
| `!=` | Strings are not equal |
| `-z` | String is empty |
| `-n` | String is not empty |

### Validate user input

```bash
#!/bin/bash

read -r -p "Enter application name: " APP

if [[ -z "$APP" ]]; then
    echo "ERROR: Application name cannot be empty"
    exit 1
fi

echo "Application: $APP"
```

---

# 18. File and directory conditions

Shell scripts can check whether files exist, whether directories are available and whether permissions are configured correctly.

| Operator | Purpose |
|---|---|
| `-e` | Path exists |
| `-f` | Regular file exists |
| `-d` | Directory exists |
| `-r` | File is readable |
| `-w` | File is writable |
| `-x` | File is executable |
| `-s` | File exists and is not empty |
| `-L` | Path is a symbolic link |

## Example: Check configuration file

```bash
#!/bin/bash

FILE="/etc/ssh/sshd_config"

if [[ -f "$FILE" ]]; then
    echo "SSH configuration file exists"
else
    echo "SSH configuration file is missing"
fi
```

## Example: Create a directory if missing

```bash
#!/bin/bash

DIRECTORY="$HOME/application/logs"

if [[ ! -d "$DIRECTORY" ]]; then
    mkdir -p "$DIRECTORY"
    echo "Directory created"
else
    echo "Directory already exists"
fi
```

The `!` operator reverses the condition.

This script also demonstrates **idempotency**: repeatedly executing it does not create duplicate directories.

---

# 19. Logical operators

Logical operators allow us to combine multiple conditions.

| Operator | Meaning |
|---|---|
| `&&` | Logical AND |
| `\|\|` | Logical OR |
| `!` | Logical NOT |

## AND condition

```bash
CPU_USAGE=85
MEMORY_USAGE=90

if [[ "$CPU_USAGE" -gt 80 && "$MEMORY_USAGE" -gt 80 ]]; then
    echo "Both CPU and memory utilization are high"
fi
```

## OR condition

```bash
if [[ "$CPU_USAGE" -gt 80 || "$MEMORY_USAGE" -gt 80 ]]; then
    echo "At least one resource has high utilization"
fi
```

These operators can also connect commands.

```bash
mkdir -p backup && echo "Directory created successfully"
```

The second command executes only if the first succeeds.

```bash
ls /missing-directory || echo "Command failed"
```

The second command executes only if the first fails.

---

# 20. Case statements

A `case` statement is useful when there are multiple possible input values.

```bash
#!/bin/bash

read -r -p "Enter environment: " ENVIRONMENT

case "$ENVIRONMENT" in
    dev)
        echo "Development environment"
        ;;
    test)
        echo "Testing environment"
        ;;
    prod)
        echo "Production environment"
        ;;
    *)
        echo "Invalid environment"
        exit 1
        ;;
esac
```

| Syntax | Purpose |
|---|---|
| `case` | Starts the selection |
| `in` | Begins pattern matching |
| `;;` | Ends a matching branch |
| `*` | Default pattern |
| `esac` | Ends the case statement |

### Real-world use

Service management scripts often accept commands such as:

```bash
./manage-app.sh start
./manage-app.sh stop
./manage-app.sh restart
./manage-app.sh status
```

A `case` statement can select the appropriate operation.

---

# 21. Loops in shell scripting

Loops allow us to execute commands repeatedly.

There are three common types:

| Loop | Usage |
|---|---|
| `for` | Iterate over a collection of values |
| `while` | Repeat while a condition is true |
| `until` | Repeat until a condition becomes true |

## 21.1 For loop

```bash
#!/bin/bash

for NUMBER in 1 2 3 4 5; do
    echo "Number: $NUMBER"
done
```

Output:

```text
Number: 1
Number: 2
Number: 3
Number: 4
Number: 5
```

Using brace expansion:

```bash
for NUMBER in {1..5}; do
    echo "$NUMBER"
done
```

Using C-style arithmetic:

```bash
for ((i=1; i<=5; i++)); do
    echo "$i"
done
```

### Real-world example: Check multiple services

```bash
#!/bin/bash

for SERVICE in ssh nginx containerd; do

    if systemctl is-active --quiet "$SERVICE"; then
        echo "$SERVICE is running"
    else
        echo "$SERVICE is inactive or unavailable"
    fi

done
```

`systemctl is-active --quiet` suppresses normal output and returns an exit status that the `if` statement evaluates.

## 21.2 While loop

```bash
#!/bin/bash

COUNT=1

while [[ "$COUNT" -le 5 ]]; do
    echo "Count: $COUNT"
    COUNT=$((COUNT + 1))
done
```

The loop continues while the condition is true.

### Continuous monitoring example

```bash
#!/bin/bash

while true; do
    date
    free -h
    sleep 5
done
```

The script displays memory utilization every five seconds.

Press `Ctrl+C` to stop it.

## 21.3 Until loop

```bash
#!/bin/bash

COUNT=1

until [[ "$COUNT" -gt 5 ]]; do
    echo "$COUNT"
    COUNT=$((COUNT + 1))
done
```

Unlike `while`, an `until` loop continues while its condition is false.

## 21.4 Break and continue

`break` terminates the loop.

```bash
for NUMBER in {1..10}; do

    if [[ "$NUMBER" -eq 5 ]]; then
        break
    fi

    echo "$NUMBER"
done
```

Output:

```text
1
2
3
4
```

`continue` skips the current iteration.

```bash
for NUMBER in {1..5}; do

    if [[ "$NUMBER" -eq 3 ]]; then
        continue
    fi

    echo "$NUMBER"
done
```

Output:

```text
1
2
4
5
```

---

# 22. Arrays in Bash

Arrays allow multiple values to be stored inside one variable.

```bash
SERVICES=("ssh" "nginx" "containerd")
```

Array indexing starts from zero.

```bash
echo "${SERVICES[0]}"
echo "${SERVICES[1]}"
echo "${SERVICES[2]}"
```

Output:

```text
ssh
nginx
containerd
```

| Expression | Purpose |
|---|---|
| `${SERVICES[0]}` | First element |
| `${SERVICES[@]}` | All elements |
| `${#SERVICES[@]}` | Number of elements |
| `SERVICES+=("docker")` | Append an element |

Iterate over an array:

```bash
#!/bin/bash

SERVICES=("ssh" "nginx" "containerd")

for SERVICE in "${SERVICES[@]}"; do
    echo "Checking $SERVICE"
    systemctl is-active "$SERVICE"
done
```

Arrays are useful when maintaining lists of servers, services, directories, applications and environments.

---

# 23. Functions in shell scripting

Functions allow us to group reusable commands together.

```bash
#!/bin/bash

greet() {
    echo "Welcome to Linux"
    echo "Learning shell scripting"
}

greet
greet
```

## Function with arguments

```bash
#!/bin/bash

greet() {
    local NAME="$1"
    echo "Welcome, $NAME"
}

greet "Sahil"
greet "DevOps Engineer"
```

The `local` keyword restricts the variable to the function's scope.

## Real-world example: Reusable service check

```bash
#!/bin/bash

check_service() {
    local SERVICE="$1"

    if systemctl is-active --quiet "$SERVICE"; then
        echo "[OK] $SERVICE is running"
    else
        echo "[ERROR] $SERVICE is not running"
        return 1
    fi
}

check_service ssh
check_service nginx
check_service containerd
```

### `return` vs `exit`

| Command | Behaviour |
|---|---|
| `return 0` | Returns success from a function |
| `return 1` | Returns failure from a function |
| `exit 0` | Terminates the entire script successfully |
| `exit 1` | Terminates the entire script with failure |

Functions improve readability, maintainability and code reuse.

---

# 24. Standard input, output and error

Linux processes normally have three standard communication streams.

```text
                     Linux Process

Keyboard ───────────► STDIN  (0)

                      STDOUT (1) ─────► Terminal

                      STDERR (2) ─────► Terminal
```

| Stream | File descriptor | Purpose |
|---|---:|---|
| STDIN | 0 | Input |
| STDOUT | 1 | Normal output |
| STDERR | 2 | Error output |

Understanding these streams is essential for logging and troubleshooting.

## Output redirection

```bash
date > report.txt
```

The `>` operator writes output into a file, overwriting existing content.

```bash
date >> report.txt
```

The `>>` operator appends output to the file.

## Error redirection

```bash
ls /missing-directory 2> error.log
```

Only error output is written to `error.log`.

## Separate output and errors

```bash
ls /etc /missing-directory > output.log 2> error.log
```

## Combine output and errors

```bash
ls /etc /missing-directory > combined.log 2>&1
```

Here, `2>&1` redirects standard error to the same destination as standard output.

Bash also supports:

```bash
ls /etc /missing-directory &> combined.log
```

## Discard output

```bash
ls /etc > /dev/null
```

`/dev/null` is a special device that discards anything written to it.

| Redirection | Purpose |
|---|---|
| `>` | Overwrite standard output file |
| `>>` | Append standard output |
| `<` | Read standard input from a file |
| `2>` | Redirect errors |
| `2>>` | Append errors |
| `2>&1` | Send errors to the current standard output destination |
| `&>` | Redirect both output and errors in Bash |

---

# 25. Pipes in Linux

A pipe connects the standard output of one command to the standard input of another command.

```bash
command1 | command2 | command3
```

For example:

```bash
ps -ef | grep nginx
```

```text
ps -ef
   │
   │ Process information
   ▼
 grep nginx
   │
   ▼
 Matching lines
```

## Example: Count processes

```bash
ps -e --no-headers | wc -l
```

| Command | Purpose |
|---|---|
| `ps -e` | Displays all processes |
| `--no-headers` | Removes the output header |
| `wc -l` | Counts lines |

## Example: Find errors in application logs

```bash
grep "ERROR" application.log | wc -l
```

This counts the number of lines containing `ERROR`.

## Example: Find the largest files

```bash
du -ah "$HOME" | sort -rh | head -n 10
```

| Command | Purpose |
|---|---|
| `du -a` | Displays disk usage for files and directories |
| `-h` | Human-readable sizes |
| `sort -r` | Reverse sorting |
| `sort -h` | Sorts human-readable sizes |
| `head -n 10` | Displays the first ten lines |

This is a common SRE troubleshooting operation when investigating high disk utilization.

---

# 26. Important text-processing commands

Shell scripting becomes particularly powerful when combined with Linux text-processing utilities.

| Command | Purpose |
|---|---|
| `grep` | Search for matching text |
| `awk` | Process columns and structured text |
| `sed` | Transform text streams |
| `cut` | Extract fields |
| `sort` | Sort lines |
| `uniq` | Identify adjacent duplicate lines |
| `wc` | Count lines, words or bytes |
| `head` | Display beginning of input |
| `tail` | Display end of input |
| `tr` | Translate or remove characters |
| `tee` | Display output and simultaneously write it to a file |
| `jq` | Process JSON data |

## 26.1 Understanding grep

Create a sample application log.

```bash
cat > application.log <<'EOF'
INFO Application started
INFO User authenticated
ERROR Database connection failed
WARNING Memory utilization high
ERROR Request timeout
INFO Application running
EOF
```

Find errors:

```bash
grep "ERROR" application.log
```

Case-insensitive search:

```bash
grep -i "error" application.log
```

Display line numbers:

```bash
grep -n "ERROR" application.log
```

Count matching lines:

```bash
grep -c "ERROR" application.log
```

Exclude matching lines:

```bash
grep -v "INFO" application.log
```

## 26.2 Understanding awk

Execute:

```bash
df -h
```

Example output:

```text
Filesystem      Size  Used Avail Use% Mounted on
/dev/root        30G   21G    9G  70% /
```

Extract the fifth column:

```bash
df -h / | awk 'NR==2 {print $5}'
```

Output:

```text
70%
```

| Expression | Meaning |
|---|---|
| `NR` | Current record or line number |
| `NR==2` | Select second line |
| `$5` | Fifth field |
| `print` | Display the selected value |

Remove the percentage sign:

```bash
df -h / | awk 'NR==2 {print $5}' | tr -d '%'
```

Output:

```text
70
```

Now we can store the number in a variable and perform numeric comparisons.

## 26.3 Understanding sed

```bash
echo "environment=development" | sed 's/development/production/'
```

Output:

```text
environment=production
```

The syntax is:

```text
s/old-value/new-value/
```

`sed` is useful for transforming configuration files and text streams.

## 26.4 Understanding tee

```bash
date | tee report.txt
```

This displays the date in the terminal and writes it into `report.txt`.

Append instead of overwriting:

```bash
date | tee -a report.txt
```

It is particularly useful when you want to observe a script's output while simultaneously saving a report.

---

# 27. Here documents — Heredoc

You may have already seen this syntax when configuring Kubernetes nodes.

```bash
cat <<EOF
Hello
Welcome to Linux
This is a multiline message
EOF
```

A heredoc allows multiple lines of text to be passed as input to a command.

## Create a configuration file

```bash
cat > application.conf <<'EOF'
APP_NAME=banking-app
ENVIRONMENT=development
PORT=8080
EOF
```

Verify:

```bash
cat application.conf
```

## Create a privileged configuration file

For example, during Kubernetes node preparation:

```bash
cat <<EOF | sudo tee /etc/modules-load.d/k8s.conf
overlay
br_netfilter
EOF
```

Here:

| Component | Responsibility |
|---|---|
| `cat <<EOF` | Provides multiline input |
| `\|` | Passes input to the next command |
| `sudo` | Executes the following command with elevated privileges |
| `tee` | Writes the content into the specified file |
| `EOF` | Marks the end of the input |

### Quoted vs unquoted heredoc delimiter

```bash
NAME="Linux"

cat <<EOF
Welcome to $NAME
EOF
```

Output:

```text
Welcome to Linux
```

With a quoted delimiter:

```bash
cat <<'EOF'
Welcome to $NAME
EOF
```

Output:

```text
Welcome to $NAME
```

Quoting the delimiter prevents variable and command substitution inside the heredoc.

---

# 28. Error handling in shell scripting

Consider this script:

```bash
#!/bin/bash

cd /directory-that-does-not-exist

echo "Performing backup"
```

Even if the `cd` command fails, Bash normally continues to execute the next command.

This can cause serious problems in production automation.

## Explicit error handling

```bash
#!/bin/bash

if ! cd /directory-that-does-not-exist; then
    echo "ERROR: Unable to access directory" >&2
    exit 1
fi

echo "Performing backup"
```

Now the script terminates if it cannot access the required directory.

## Bash strict-mode options

Many production scripts begin with:

```bash
#!/bin/bash

set -euo pipefail
```

| Option | Purpose |
|---|---|
| `-e` | Exits on certain unhandled command failures |
| `-u` | Treats expansion of unset variables as an error |
| `-o pipefail` | Allows pipeline failures to propagate instead of considering only the last command |

### Understanding pipefail

Consider:

```bash
false | true
echo $?
```

Output:

```text
0
```

The first command failed, but the final command succeeded.

Now:

```bash
set -o pipefail

false | true
echo $?
```

Output:

```text
1
```

The pipeline now reports failure.

**Important:** `set -e` has exceptions, particularly inside conditional statements and certain compound commands. Strict mode is helpful but does not replace deliberate error handling.

---

# 29. Debugging shell scripts

## Check syntax without executing

```bash
bash -n script.sh
```

The `-n` flag parses the script and checks Bash syntax without executing its commands.

## Trace execution

```bash
bash -x script.sh
```

The `-x` flag displays commands as they are executed, after relevant expansions.

Example:

```text
+ NAME=Sahil
+ echo 'Welcome Sahil'
Welcome Sahil
```

This helps identify incorrect variable values and unexpected execution paths.

Do not enable tracing on scripts that process secrets unless you have appropriate safeguards.

## ShellCheck

ShellCheck is a static analysis tool for shell scripts.

Install it:

```bash
sudo apt update
sudo apt install -y shellcheck
```

Analyze a script:

```bash
shellcheck script.sh
```

ShellCheck identifies common problems such as missing quotes, incorrect variable expansion, portability issues and potentially unsafe constructs.

Official resource: [ShellCheck](https://www.shellcheck.net/?utm_source=chatgpt.com)

---

# 30. Practical Lab 1 — Server health monitoring script

Now let us combine the concepts we have learned.

### Objective

Create a script that collects basic server health information and stores it in a report.

Create:

```bash
nano server-health.sh
```

```bash
#!/bin/bash

set -euo pipefail

REPORT_DIR="$HOME/health-reports"
TIMESTAMP=$(date +%Y-%m-%d_%H-%M-%S)
REPORT_FILE="$REPORT_DIR/health-${TIMESTAMP}.log"

mkdir -p "$REPORT_DIR"

{
    echo "===================================="
    echo "       SERVER HEALTH REPORT"
    echo "===================================="

    echo "Hostname: $(hostname)"
    echo "Date: $(date)"
    echo "User: $(whoami)"

    echo
    echo "===== SYSTEM UPTIME ====="
    uptime

    echo
    echo "===== MEMORY UTILIZATION ====="
    free -h

    echo
    echo "===== DISK UTILIZATION ====="
    df -h

    echo
    echo "===== INODE UTILIZATION ====="
    df -i

    echo
    echo "===== FAILED SERVICES ====="
    systemctl --failed --no-pager

} | tee "$REPORT_FILE"

echo "Report saved to: $REPORT_FILE"
```

Execute:

```bash
chmod u+x server-health.sh
./server-health.sh
```

Check generated reports:

```bash
ls -lh ~/health-reports/
```

### Concepts used

| Concept | Where used |
|---|---|
| Variables | Report directory and filename |
| Command substitution | Date, hostname and username |
| Directory management | `mkdir -p` |
| Command grouping | `{ }` |
| Pipes | Sending report output to `tee` |
| Logging | Timestamped report file |
| Error handling | `set -euo pipefail` |

### Real-world benefit

An SRE can collect standardized diagnostic information from multiple servers during an incident.

---

# 31. Practical Lab 2 — Disk utilization monitoring

### Objective

Generate a warning when root filesystem utilization exceeds a threshold.

```bash
nano disk-monitor.sh
```

```bash
#!/bin/bash

set -euo pipefail

THRESHOLD=80
CRITICAL=90

DISK_USAGE=$(df --output=pcent / | tail -n 1 | tr -d ' %')

echo "Server: $(hostname)"
echo "Root filesystem usage: ${DISK_USAGE}%"

if [[ "$DISK_USAGE" -ge "$CRITICAL" ]]; then

    echo "CRITICAL: Disk utilization is above the critical threshold"
    exit 2

elif [[ "$DISK_USAGE" -ge "$THRESHOLD" ]]; then

    echo "WARNING: Disk utilization is above the warning threshold"
    exit 1

else

    echo "OK: Disk utilization is normal"
    exit 0

fi
```

Execute:

```bash
bash disk-monitor.sh
```

### How it works

```text
df --output=pcent /
         │
         ▼
       Use%
        85%
         │
         ▼
     tail -n 1
         │
         ▼
        85%
         │
         ▼
      tr -d ' %'
         │
         ▼
         85
         │
         ▼
    Compare thresholds
         │
         ▼
       WARNING
```

| Utilization | Status | Script exit code |
|---:|---|---:|
| 60% | OK | 0 |
| 79% | OK | 0 |
| 80% | WARNING | 1 |
| 89% | WARNING | 1 |
| 90% | CRITICAL | 2 |

These exit codes are conventions defined by this particular monitoring script.

For testing, lower the thresholds rather than intentionally filling the server's disk.

---

# 32. Practical Lab 3 — Automatic service recovery

### Objective

Check whether Nginx is running and attempt to start it if it is stopped.

This demonstrates basic automated incident remediation.

## Install Nginx

```bash
sudo apt update
sudo apt install -y nginx
```

## Create the script

```bash
nano service-monitor.sh
```

```bash
#!/bin/bash

set -euo pipefail

SERVICE="nginx"

log_message() {
    echo "[$(date '+%Y-%m-%d %H:%M:%S')] $1"
}

if systemctl is-active --quiet "$SERVICE"; then

    log_message "OK: $SERVICE is running"

else

    log_message "WARNING: $SERVICE is not running"
    log_message "Attempting to start $SERVICE"

    if sudo systemctl start "$SERVICE"; then

        if systemctl is-active --quiet "$SERVICE"; then
            log_message "SUCCESS: $SERVICE is running again"
        else
            log_message "ERROR: Service is still inactive"
            exit 1
        fi

    else

        log_message "ERROR: Unable to start $SERVICE"
        exit 1

    fi

fi
```

## Test normal operation

```bash
bash service-monitor.sh
```

## Simulate an incident

On your disposable training server:

```bash
sudo systemctl stop nginx
```

Check:

```bash
systemctl is-active nginx
```

Execute your script:

```bash
bash service-monitor.sh
```

Expected output:

```text
WARNING: nginx is not running
Attempting to start nginx
SUCCESS: nginx is running again
```

Verify:

```bash
systemctl is-active nginx
```

Output:

```text
active
```

### Real-world SRE architecture

```text
Service failure
      │
      ▼
Monitoring script
      │
      ▼
Detect inactive service
      │
      ▼
Attempt recovery
      │
      ▼
Verify service status
      │
      ├── Success → Record recovery
      │
      └── Failure → Escalate incident
```

In production, systemd restart policies, Kubernetes liveness probes and dedicated monitoring systems are often better alternatives for continuous recovery. Automated remediation should also have safeguards against repeated restart loops.

---

# 33. Practical Lab 4 — Automated backup script

### Objective

Create timestamped compressed backups of an application directory.

## Create sample application files

```bash
mkdir -p ~/demo-app

echo "Application configuration" > ~/demo-app/config.txt
echo "Application content" > ~/demo-app/index.html
```

## Create the script

```bash
nano backup.sh
```

```bash
#!/bin/bash

set -euo pipefail

SOURCE="$HOME/demo-app"
DESTINATION="$HOME/backups"
TIMESTAMP=$(date +%Y-%m-%d_%H-%M-%S)
BACKUP_FILE="$DESTINATION/app-${TIMESTAMP}.tar.gz"

if [[ ! -d "$SOURCE" ]]; then
    echo "ERROR: Source directory does not exist" >&2
    exit 1
fi

mkdir -p "$DESTINATION"

echo "Starting backup..."

if tar -czf "$BACKUP_FILE" \
    -C "$(dirname "$SOURCE")" \
    "$(basename "$SOURCE")"; then

    echo "Backup created: $BACKUP_FILE"

else

    echo "ERROR: Backup failed" >&2
    exit 1

fi
```

Execute:

```bash
bash backup.sh
```

Verify:

```bash
ls -lh ~/backups/
```

### Understanding tar flags

| Flag | Purpose |
|---|---|
| `-c` | Creates an archive |
| `-z` | Compresses using gzip |
| `-f` | Specifies the archive filename |
| `-C` | Changes directory before processing files |
| `-t` | Lists archive contents |
| `-x` | Extracts archive contents |

Inspect the latest archive:

```bash
BACKUP=$(find "$HOME/backups" -maxdepth 1 -name '*.tar.gz' | sort | tail -n 1)

tar -tzf "$BACKUP"
```

A production backup solution should additionally include encryption, off-server storage, retention policies, integrity verification and restoration testing.

---

# 34. Practical Lab 5 — Application log analysis

Considering a banking application, suppose we want to analyze errors without exposing customer data.

Create a fictional, sanitized application log:

```bash
cat > banking-app.log <<'EOF'
INFO service=payment status=success
ERROR service=payment reason=database_timeout
INFO service=auth status=success
ERROR service=payment reason=database_timeout
WARNING service=auth reason=high_latency
ERROR service=auth reason=connection_failed
INFO service=payment status=success
EOF
```

Create:

```bash
nano log-analyzer.sh
```

```bash
#!/bin/bash

set -euo pipefail

LOG_FILE="${1:-banking-app.log}"

if [[ ! -f "$LOG_FILE" ]]; then
    echo "ERROR: Log file does not exist" >&2
    exit 1
fi

TOTAL=$(wc -l < "$LOG_FILE")

ERRORS=$(awk '$1 == "ERROR" {count++} END {print count+0}' "$LOG_FILE")

WARNINGS=$(awk '$1 == "WARNING" {count++} END {print count+0}' "$LOG_FILE")

echo "===== LOG ANALYSIS REPORT ====="

echo "Total log entries: $TOTAL"
echo "Total errors: $ERRORS"
echo "Total warnings: $WARNINGS"

echo
echo "===== ERROR FREQUENCY ====="

awk '$1 == "ERROR" {print $NF}' "$LOG_FILE" |
    sort |
    uniq -c |
    sort -nr
```

Execute:

```bash
bash log-analyzer.sh banking-app.log
```

Expected output:

```text
===== LOG ANALYSIS REPORT =====
Total log entries: 7
Total errors: 3
Total warnings: 1

===== ERROR FREQUENCY =====
      2 reason=database_timeout
      1 reason=connection_failed
```

### New concepts

| Expression | Meaning |
|---|---|
| `${1:-banking-app.log}` | Uses the first argument or a default filename |
| `wc -l < file` | Counts lines without displaying the filename |
| `awk '$1 == "ERROR"'` | Selects records whose first field is ERROR |
| `$NF` | Last field of an awk record |
| `uniq -c` | Counts adjacent identical lines |
| `sort -nr` | Sorts numerically in descending order |

This is a basic version of the log aggregation and analysis performed by Loki, OpenSearch and other observability platforms.

---

# 35. Automating shell scripts using cron

Writing a script automates a sequence of commands. Scheduling the script automates when those commands execute.

Cron is a Linux scheduling service.

```bash
sudo systemctl status cron
```

Edit the current user's scheduled jobs:

```bash
crontab -e
```

## Cron syntax

```text
*     *     *     *     *     command
│     │     │     │     │
│     │     │     │     └── Day of week
│     │     │     └──────── Month
│     │     └────────────── Day of month
│     └──────────────────── Hour
└────────────────────────── Minute
```

| Field | Allowed values |
|---|---|
| Minute | 0–59 |
| Hour | 0–23 |
| Day of month | 1–31 |
| Month | 1–12 |
| Day of week | 0–7, with 0 and 7 representing Sunday |

### Common scheduling examples

| Cron expression | Schedule |
|---|---|
| `* * * * *` | Every minute |
| `*/5 * * * *` | Every five minutes |
| `0 * * * *` | Every hour |
| `0 9 * * *` | Every day at 9 AM |
| `0 18 * * 1-5` | Weekdays at 6 PM |
| `0 0 * * 0` | Every Sunday at midnight |

## Schedule the disk monitoring script

For the standard Ubuntu EC2 user, add:

```cron
*/5 * * * * /bin/bash /home/ubuntu/shell-labs/disk-monitor.sh >> /home/ubuntu/disk-monitor.log 2>&1
```

This executes the disk monitoring script every five minutes and appends its output to a log file.

Verify scheduled jobs:

```bash
crontab -l
```

Check cron logs:

```bash
sudo journalctl -u cron -n 50
```

Monitor the generated log:

```bash
tail -f ~/disk-monitor.log
```

### Important considerations

Cron normally uses a limited environment, so use absolute paths where possible. It also follows the server's configured timezone, which may be UTC on EC2.

A modern alternative to cron is **systemd timers**, which provide additional integration with service management, dependencies and system logging.

---

# 36. Shell scripting in DevOps and SRE

Shell scripting is used across almost every stage of infrastructure and application management.

| Technology | Shell scripting use case |
|---|---|
| AWS EC2 | User data and server bootstrapping |
| AWS CLI | Cloud resource management |
| Docker | Container entrypoint scripts |
| Kubernetes | Node preparation and troubleshooting |
| Terraform | Supporting automation and validation |
| Ansible | Custom operational commands |
| GitHub Actions | CI/CD pipeline steps |
| Jenkins | Build and deployment automation |
| Prometheus | Custom metric collection |
| Linux | Backup, monitoring and maintenance |
| Databases | Backup and connectivity checks |
| Security | Permission and compliance auditing |

## Example: AWS EC2 user data

When creating an EC2 instance, we can provide a shell script as user data.

```bash
#!/bin/bash

set -euo pipefail

apt-get update
apt-get install -y nginx

systemctl enable --now nginx

echo "Configured using EC2 User Data" > /var/www/html/index.html
```

During the initial boot, cloud-init can execute this script to configure the server automatically.

## Example: GitHub Actions

```yaml
- name: Validate application
  run: |
    echo "Starting validation"
    bash -n deploy.sh
    bash deploy.sh
```

The shell script's exit code helps GitHub Actions determine whether the pipeline step succeeds or fails.

---

# 37. Shell scripting vs Python vs Ansible vs Terraform

These tools are complementary rather than direct replacements for each other.

| Feature | Bash | Python | Ansible | Terraform |
|---|---|---|---|---|
| Primary purpose | Command automation | General-purpose programming | Configuration management | Infrastructure provisioning |
| Learning difficulty | Low initially | Moderate | Low to moderate | Moderate |
| Linux command execution | Excellent | Good | Excellent | Limited |
| Complex data processing | Limited | Excellent | Moderate | Limited |
| Managing hundreds of servers | Possible but complex | Possible | Excellent | Not its primary purpose |
| Idempotency | Must be implemented | Must be implemented | Supported by many modules | Desired-state infrastructure management |
| Infrastructure state file | No | No | Not normally | Yes |
| External API integration | Possible | Excellent | Good | Excellent through providers |
| Error handling | Basic | Advanced | Task-based | Infrastructure operation-based |

### When should you use Bash?

Bash is ideal for small operational scripts, Linux command automation, startup scripts, CI/CD steps, log processing and basic server monitoring.

### When should you use Python instead?

Python is generally better when automation requires complex logic, JSON processing, API integrations, advanced error handling, extensive testing or large maintainable codebases.

### When should you use Ansible instead?

Ansible is generally better when you need to consistently configure multiple servers, manage packages, deploy configuration files and maintain desired configuration states.

### When should you use Terraform instead?

Terraform is generally better when creating and managing cloud infrastructure such as EC2 instances, VPCs, subnets, security groups and load balancers.

A typical DevOps architecture combines them:

```text
Terraform
    │
    │ Provision infrastructure
    ▼
Ansible
    │
    │ Configure servers
    ▼
Shell scripts
    │
    │ Perform operational tasks
    ▼
Docker and Kubernetes
    │
    │ Run applications
    ▼
Prometheus and Grafana
    │
    │ Monitor applications
    ▼
SRE Team
```

---

# 38. Shell scripting best practices

| Best practice | Example |
|---|---|
| Specify the interpreter | `#!/bin/bash` |
| Quote variables | `"$FILE"` |
| Validate input | `[[ -z "$INPUT" ]]` |
| Check file existence | `[[ -f "$FILE" ]]` |
| Handle command failures | `if command; then ...` |
| Use meaningful variable names | `BACKUP_DIRECTORY` |
| Use functions | `check_service()` |
| Use absolute paths for scheduled jobs | `/usr/bin/...` |
| Return meaningful exit codes | `exit 1` |
| Avoid hardcoded credentials | Use a secret manager |
| Validate syntax | `bash -n script.sh` |
| Perform static analysis | `shellcheck script.sh` |
| Maintain version control | Git |
| Make scripts idempotent where possible | Check existing state |
| Maintain appropriate logs | Timestamped operational messages |
| Follow least privilege | Avoid unnecessary root execution |

---

# 39. Recommended learning sequence

For someone completely new to Linux, I recommend learning shell scripting in the following order.

| Level | Topics | Practical exercise |
|---|---|---|
| 1 — Beginner | Terminal, shell, commands, permissions | Hello World script |
| 2 — Fundamentals | Variables, quoting, user input | Interactive information script |
| 3 — Command execution | Arguments, substitution, exit codes | Server information report |
| 4 — Decision making | If, else, elif, case | Disk utilization monitor |
| 5 — Repetition | For, while, until, arrays | Multiple service monitoring |
| 6 — Data processing | Pipes, grep, awk, sed | Application log analyzer |
| 7 — Reusability | Functions and variable scope | Service management script |
| 8 — Reliability | Error handling and debugging | Automatic service recovery |
| 9 — Automation | Cron and systemd timers | Scheduled health checks |
| 10 — DevOps integration | AWS, Docker, Kubernetes, CI/CD | Automated infrastructure configuration |

## Official learning resources

| Resource | Purpose |
|---|---|
| [GNU Bash Reference Manual](https://www.gnu.org/software/bash/manual/bash.html?utm_source=chatgpt.com) | Complete Bash documentation |
| [GNU Coreutils Manual](https://www.gnu.org/software/coreutils/manual/?utm_source=chatgpt.com) | Linux command documentation |
| [ShellCheck](https://www.shellcheck.net/?utm_source=chatgpt.com) | Shell script validation |
| [Linux Manual Pages](https://man7.org/linux/man-pages/?utm_source=chatgpt.com) | Linux commands and system interfaces |
| [BashGuide](https://mywiki.wooledge.org/BashGuide?utm_source=chatgpt.com) | Practical Bash learning guide |

You can also access documentation directly from your Linux terminal:

```bash
man bash
man grep
man awk
man sed
man tar
man crontab
```

For Bash built-in commands:

```bash
help read
help echo
help if
help for
help set
```

**The most important thing to understand is that shell scripting is not simply writing Linux commands into a file. It is adding decision-making, repetition, validation, error handling and automation to those commands.**

For your SRE and DevOps training, the five practical labs above provide a progression from basic Linux commands to monitoring, incident remediation, backup automation and log analysis.

The examples assume Ubuntu 24.04, Bash, GNU command-line utilities and systemd. They are designed for a disposable training environment and have not been executed on your actual EC2 instances.
