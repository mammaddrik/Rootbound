
<p align="center">
  <img src="../../media/images/Linux/Day-13/image_01.png" alt="RootBound-Day-13">
</p>

# Day 13 — Shell Programming

## Table of Contents

- [Day 13 — Shell Programming](#day-13--shell-programming)
  - [Table of Contents](#table-of-contents)
  - [Shell Programming](#shell-programming)
    - [Understanding Shell Scripting](#understanding-shell-scripting)
    - [Creating and Executing Shell Scripts](#creating-and-executing-shell-scripts)
    - [Understanding Shell Variables](#understanding-shell-variables)
    - [Working with Environment Variables](#working-with-environment-variables)
    - [Understanding Quoting and Expansion](#understanding-quoting-and-expansion)
    - [Working with User Input and Output](#working-with-user-input-and-output)
    - [Understanding Operators and Expressions](#understanding-operators-and-expressions)
    - [Working with Conditional Statements](#working-with-conditional-statements)
    - [Working with Loops](#working-with-loops)
    - [Working with Functions](#working-with-functions)
    - [Working with Command-Line Arguments](#working-with-command-line-arguments)
    - [Understanding Exit Status and Error Handling](#understanding-exit-status-and-error-handling)
    - [Debugging and Troubleshooting Shell Scripts](#debugging-and-troubleshooting-shell-scripts)
    - [Understanding Shell Script Best Practices](#understanding-shell-script-best-practices)
  - [Practical Exercises](#practical-exercises)

---


## Shell Programming

Shell programming is the process of writing scripts that automate tasks, execute commands, manage files, process data, and control system operations through a command-line interpreter.

In Linux, shell scripting is an essential skill for system administrators, DevOps engineers, and developers because it allows repetitive tasks to be automated and complex operations to be executed consistently.

Bash (Bourne Again Shell) is one of the most widely used shells in Linux. It provides variables, conditional statements, loops, functions, arrays, input/output handling, and error-handling mechanisms that allow users to create powerful automation scripts.

## Understanding Shell Scripting

### What Is a Shell?

A shell is a command-line interpreter that provides an interface between users and the operating system.

It accepts commands, interprets them, and requests the operating system to execute the corresponding programs.

When a user enters a command in a terminal, the shell processes that command and displays the result.

For example:

```bash
ls -l /home
```

The shell interprets this command and executes the `ls` program with the specified arguments.

Common responsibilities of a shell include:

- Interpreting and executing commands.
- Managing environment variables.
- Handling input and output redirection.
- Connecting commands through pipelines.
- Supporting command history.
- Performing filename expansion.
- Managing foreground and background jobs.
- Providing scripting capabilities.
- Controlling command execution through conditions and loops.

### Understanding Common Linux Shells

Linux supports several shells, each with its own features and behavior.

| Shell | Description |
|---|---|
| `sh` | Traditional Unix shell interface and POSIX shell standard. |
| `bash` | Bourne Again Shell, widely used in Linux distributions. |
| `zsh` | Interactive shell with advanced customization and completion features. |
| `fish` | User-friendly shell with interactive features and a different scripting syntax. |
| `ksh` | KornShell, a shell with scripting and interactive capabilities. |
| `dash` | Lightweight POSIX-compatible shell commonly used for system scripts. |

Although these shells share many concepts, their scripting syntax and supported features are not always identical.

This section primarily focuses on Bash.

### What Is Bash?

Bash stands for Bourne Again Shell.

It is a command-line interpreter and scripting language developed as part of the GNU Project.

Bash is commonly used as the default interactive shell on many Linux systems.

It provides features such as:

- Command execution.
- Variables and arrays.
- Conditional statements.
- Loops.
- Functions.
- Command substitution.
- Arithmetic operations.
- Input and output redirection.
- Job control.
- Command history.
- Shell expansion.

Check the current Bash version:

```bash
bash --version
```

Display the path of the Bash executable:

```bash
command -v bash
```

Display the configured login shell:

```bash
echo "$SHELL"
```

Display the currently running shell process:

```bash
ps -p "$$" -o pid,comm,args
```

The `SHELL` environment variable usually identifies the user's configured login shell. It does not necessarily identify the shell currently executing a command.

### Understanding Interactive and Non-Interactive Shells

A shell can operate in different modes.

**Interactive Shell**

An interactive shell allows users to enter commands directly.

For example:

```bash
bash
```

After starting Bash, users can enter commands, navigate directories, execute programs, and interact with the shell.

Interactive shells commonly provide:

- Command history.
- Command-line editing.
- Aliases.
- Prompt customization.
- Interactive completion.
- Job control.

**Non-Interactive Shell**

A non-interactive shell executes commands without requiring continuous user interaction.

Shell scripts are commonly executed in non-interactive shells.

For example:

```bash
bash script.sh
```

The shell reads and executes the commands in the script.

Non-interactive shells generally do not provide the same interactive features as interactive shells.

### Understanding Shell Scripts

A shell script is a text file containing a sequence of commands that a shell executes.

Instead of entering commands manually, users can store them in a file and execute them whenever needed.

For example, create a script named `hello.sh`:

```bash
#!/usr/bin/env bash

echo "Hello, Linux!"
echo "Welcome to Shell Programming."
```

Execute it using Bash:

```bash
bash hello.sh
```

Output:

```text
Hello, Linux!
Welcome to Shell Programming.
```

Shell scripts can be used for:

- System administration.
- File and directory management.
- User management.
- Service management.
- Backup automation.
- Log analysis.
- Software installation.
- System monitoring.
- Network configuration.
- Scheduled tasks.

### Understanding the Shebang

The shebang is the first line of a script and identifies the interpreter used to execute it.

It begins with:

```bash
#!
```

A common Bash shebang is:

```bash
#!/bin/bash
```

Another commonly used form is:

```bash
#!/usr/bin/env bash
```

The first form uses Bash from a specific location.

The second form searches for Bash through the user's `PATH`.

The shebang is especially important when executing a script directly:

```bash
./hello.sh
```

Without a valid interpreter declaration, direct execution may fail or use an unintended interpreter.

### Understanding Shell Script Comments

Comments are used to document scripts and explain their behavior.

Bash uses the `#` character for comments.

Single-line comment:

```bash
# This is a comment

echo "Hello"
```

Inline comment:

```bash
echo "Starting the script" # Display startup message
```

Comments are ignored during normal command execution.

Bash does not provide a dedicated multiline comment syntax. Multiple lines beginning with `#` are commonly used instead.

### Understanding Shell Built-ins and External Commands

Bash supports both built-in commands and external programs.

**Shell Built-ins**

Built-ins are implemented directly inside the shell.

Examples include:

```bash
cd
echo
read
export
unset
alias
type
```

**External Commands**

External commands are separate executable programs installed on the system.

Examples include:

```bash
ls
grep
find
sed
awk
curl
```

You can identify how Bash resolves a command using:

```bash
type cd
type ls
```

Display all available definitions of a command:

```bash
type -a echo
```

This distinction is important because built-ins and external commands may have different behavior and execution environments.

---

## Creating and Executing Shell Scripts

### Creating a Shell Script

A shell script is a regular text file containing shell commands.

You can create one using any text editor, including Nano or Vim.

For example:

```bash
nano hello.sh
```

Add the following content:

```bash
#!/usr/bin/env bash

echo "Hello, Linux!"
echo "Today I am learning Bash scripting."
```

Save the file and exit the editor.

### Understanding Script File Extensions

Shell scripts commonly use extensions such as:

- `.sh`
- `.bash`

For example:

```text
backup.sh
monitor.sh
user-manager.sh
system-report.sh
```

However, Linux does not require shell scripts to have a particular file extension.

The shebang and execution method determine which interpreter processes the file.

### Executing a Shell Script with Bash

You can execute a script by explicitly passing its filename to Bash:

```bash
bash hello.sh
```

You can also use:

```bash
/usr/bin/bash hello.sh
```

This method does not require the script to have executable permission because Bash reads the file directly.

It also does not depend on the script's executable bit.

### Making a Script Executable

To execute a script directly, it must have executable permission.

Grant execute permission to the owner:

```bash
chmod u+x hello.sh
```

Grant execute permission to everyone:

```bash
chmod +x hello.sh
```

Inspect its permissions:

```bash
ls -l hello.sh
```

Example:

```text
-rwxr-xr-x 1 user user 85 Nov 30 10:00 hello.sh
```

The `x` permission indicates that the file can be executed by the corresponding user category.

### Executing a Script Directly

After granting execute permission, run the script using:

```bash
./hello.sh
```

The `./` prefix tells the shell to execute the file from the current directory.

The current directory is not normally included in the default `PATH` environment variable for security reasons.

### Executing a Script Through Its Absolute or Relative Path

You can execute scripts using different path types.

Absolute path:

```bash
/home/user/scripts/hello.sh
```

Relative path:

```bash
./scripts/hello.sh
```

Both methods work when the script has the required permissions and a valid interpreter.

### Understanding the Current Working Directory

The current working directory affects how relative paths are interpreted.

Display the current directory:

```bash
pwd
```

Change to another directory:

```bash
cd /home/user/scripts
```

Execute a script in the current directory:

```bash
./backup.sh
```

When writing reusable scripts, avoid assuming that the user will execute them from a specific directory.

### Executing Scripts with Different Shells

A script can be executed through different interpreters.

For example:

```bash
bash script.sh
```

```bash
sh script.sh
```

However, Bash-specific scripts may not work correctly with `sh`.

For example, Bash arrays and `[[ ... ]]` are not part of the POSIX shell language.

If a script requires Bash, use the Bash interpreter specified in its shebang.

### Understanding Script Execution Environments

When you execute a script using:

```bash
bash script.sh
```

Bash normally starts a new shell process to execute the script.

Variables created inside that process do not automatically modify the parent shell.

For example:

```bash
#!/usr/bin/env bash

MY_VAR="Hello"
```

Execute the script:

```bash
bash script.sh
```

Then check the variable:

```bash
echo "$MY_VAR"
```

The variable is not normally available in the original interactive shell.

### Understanding the source Command

The `source` command executes a script in the current shell environment.

Example:

```bash
source script.sh
```

A shorter Bash-compatible form is:

```bash
. script.sh
```

Unlike executing a script as a separate process, sourcing allows changes to variables, functions, and shell settings to affect the current shell.

Example:

```bash
# variables.sh

MY_NAME="Linux User"
```

Load the file:

```bash
source variables.sh
```

Display the variable:

```bash
echo "$MY_NAME"
```

Output:

```text
Linux User
```

**Important:** Sourcing a script can also change the current directory, modify shell options, overwrite variables, or execute commands in your current shell. Only source scripts you trust.

### Understanding Script Permissions and Ownership

Script execution depends on filesystem permissions and security restrictions.

Inspect ownership:

```bash
ls -l script.sh
```

Change ownership:

```bash
sudo chown user:user script.sh
```

Set executable permissions:

```bash
chmod 750 script.sh
```

This permission setting allows:

- Owner: Read, write, and execute.
- Group: Read and execute.
- Others: No permissions.

A script may still fail to execute if its filesystem is mounted with the `noexec` option, even when it has executable permissions.

### Understanding Script Exit Behavior

A script normally finishes when its commands have completed or when it explicitly exits.

You can terminate a script using:

```bash
exit
```

Specify a successful exit status:

```bash
exit 0
```

Specify an unsuccessful exit status:

```bash
exit 1
```

Exit statuses are important when scripts are executed by other scripts, scheduled tasks, or automation systems.

---

## Understanding Shell Variables

### What Are Shell Variables?

Variables are named storage locations used to hold data during script execution.

They allow scripts to store and reuse information without repeating values throughout the code.

Variables can contain:

- Text.
- Numbers.
- File paths.
- Command output.
- Configuration values.
- User input.
- Lists of values through arrays.

For example:

```bash
#!/usr/bin/env bash

name="Linux"
version="6"

echo "$name"
echo "$version"
```

Output:

```text
Linux
6
```

### Declaring and Assigning Variables

In Bash, variables are assigned using the `=` operator.

Example:

```bash
name="Buddy"
age=25
operating_system="Linux"
```

There must be no spaces around the assignment operator.

Correct:

```bash
name="Linux"
```

Incorrect:

```bash
name = "Linux"
```

In the incorrect example, Bash interprets `name` as a command rather than a variable assignment.

### Accessing Variables

Use the `$` symbol to access a variable's value.

Example:

```bash
name="Linux"

echo "$name"
```

You can also use braces:

```bash
echo "${name}"
```

Braces make variable boundaries explicit.

For example:

```bash
name="Linux"

echo "${name}System"
```

Output:

```text
LinuxSystem
```

Without braces, Bash would look for a variable named `nameSystem`.

### Understanding Variable Naming Rules

Variable names generally follow these rules:

- They can contain letters.
- They can contain numbers after the first character.
- They can contain underscores.
- They cannot begin with a number.
- They are case-sensitive.
- Spaces are not allowed in variable names.

Valid examples:

```bash
username="admin"
user_id=1001
SERVER_NAME="web-server"
backup_path="/var/backups"
```

Invalid examples:

```bash
2users="test"
user-name="admin"
user name="admin"
```

### Understanding Case Sensitivity

Bash variable names are case-sensitive.

For example:

```bash
name="Linux"
NAME="Bash"

echo "$name"
echo "$NAME"
```

Output:

```text
Linux
Bash
```

These are two different variables.

### Understanding Variable Types

Bash variables are generally treated as strings.

However, Bash supports integer attributes and arithmetic operations.

Example:

```bash
number=10
```

Perform arithmetic:

```bash
result=$((number + 5))

echo "$result"
```

Output:

```text
15
```

You can declare an integer variable using:

```bash
declare -i count=10
```

Then:

```bash
count=count+5

echo "$count"
```

Output:

```text
15
```

The `declare -i` attribute requests integer evaluation for assignments to that variable.

Bash does not provide the same general-purpose static type system as programming languages such as C or Python.

### Displaying All Shell Variables

Display currently defined shell variables:

```bash
set
```

This may produce a large amount of output because it includes shell functions and other shell state.

Display variables exported to the environment:

```bash
printenv
```

Display a specific variable:

```bash
declare -p name
```

Display variables with their attributes:

```bash
declare -p
```

### Understanding Read-Only Variables

A variable can be marked as read-only.

Example:

```bash
readonly VERSION="1.0"
```

Attempting to change it:

```bash
VERSION="2.0"
```

Bash reports an error because the variable is read-only.

You can also use:

```bash
declare -r VERSION="1.0"
```

Read-only variables are useful for values that should not be changed during script execution.

### Removing Variables

The `unset` command removes a variable.

Example:

```bash
name="Linux"

unset name

echo "$name"
```

After removal, the variable is normally unset.

You cannot use `unset` to remove a read-only variable.

### Understanding Local Variables

Variables created inside Bash functions are normally global unless declared local.

The `local` keyword creates a function-local variable.

Example:

```bash
#!/usr/bin/env bash

greet() {
    local name="Linux"
    echo "Hello, $name"
}

greet

echo "$name"
```

The variable `name` exists only within the function's local scope.

This helps prevent functions from unintentionally modifying variables outside their scope.

### Understanding Bash Arrays

Bash supports indexed arrays and associative arrays.

Arrays allow scripts to store multiple values under one variable name.

**Indexed Arrays**

An indexed array uses numeric indexes.

Example:

```bash
servers=("web01" "web02" "db01")
```

Access the first element:

```bash
echo "${servers[0]}"
```

Output:

```text
web01
```

Access the second element:

```bash
echo "${servers[1]}"
```

Display all elements:

```bash
echo "${servers[@]}"
```

Display the number of elements:

```bash
echo "${#servers[@]}"
```

Display array indexes:

```bash
echo "${!servers[@]}"
```

Change an element:

```bash
servers[1]="web03"
```

Add a new element:

```bash
servers+=("cache01")
```

Remove an element:

```bash
unset 'servers[1]'
```

**Associative Arrays**

Associative arrays use named keys instead of numeric indexes.

They require Bash 4 or newer.

Example:

```bash
declare -A server

server[name]="web01"
server[ip]="192.168.1.10"
server[role]="web"
```

Access a value:

```bash
echo "${server[name]}"
```

Display all keys:

```bash
echo "${!server[@]}"
```

Display all values:

```bash
echo "${server[@]}"
```

Display the number of entries:

```bash
echo "${#server[@]}"
```

Associative arrays are useful for storing structured configuration information.

---

## Working with Environment Variables

### What Are Environment Variables?

Environment variables are variables made available to processes through their execution environment.

They are commonly used to provide configuration information to applications and scripts.

Examples include:

- `PATH`
- `HOME`
- `USER`
- `SHELL`
- `PWD`
- `LANG`
- `TERM`
- `EDITOR`
- `HOSTNAME`

Environment variables allow programs to access configuration values without requiring those values to be hardcoded.

### Understanding Shell Variables and Environment Variables

There is an important difference between ordinary shell variables and environment variables.

**Shell Variables**

A shell variable exists in the current shell.

Example:

```bash
name="Linux"
```

The variable is available in the current shell but is not automatically passed to child processes.

**Environment Variables**

An environment variable is exported so that child processes can access it.

Example:

```bash
export name="Linux"
```

A child process can now access the variable through its environment.

### Exporting Variables

Use the `export` command to make a variable available to child processes.

Example:

```bash
APP_NAME="RootBound"

export APP_NAME
```

You can also assign and export in one command:

```bash
export APP_VERSION="1.0"
```

Verify the variable:

```bash
printenv APP_VERSION
```

### Understanding the Parent and Child Process Environment

When a process starts, it normally receives a copy of its parent's exported environment.

Example:

```bash
#!/usr/bin/env bash

export MESSAGE="Hello from parent"

bash -c 'echo "$MESSAGE"'
```

Output:

```text
Hello from parent
```

The child process can access the exported variable.

However, changes made by the child process do not automatically modify the parent process environment.

### Understanding Common Environment Variables

| Variable | Description |
|---|---|
| `HOME` | User's home directory. |
| `USER` | Username associated with the current environment. |
| `LOGNAME` | Login name, when provided. |
| `SHELL` | Configured login shell in common environments. |
| `PATH` | Directories searched for executable commands. |
| `PWD` | Current working directory maintained by the shell. |
| `OLDPWD` | Previous working directory in Bash. |
| `HOSTNAME` | System hostname, when defined. |
| `LANG` | Default locale setting. |
| `LC_ALL` | Overrides other locale categories when set. |
| `TERM` | Terminal type. |
| `EDITOR` | Preferred text editor in many programs. |
| `TMPDIR` | Preferred temporary directory for programs that honor it. |

Inspect the home directory:

```bash
echo "$HOME"
```

Display the command search path:

```bash
echo "$PATH"
```

Display the current working directory:

```bash
echo "$PWD"
```

### Understanding the PATH Variable

`PATH` is an environment variable containing a list of directories searched when a command is executed by name.

Display the current value:

```bash
echo "$PATH"
```

Example:

```text
/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
```

The colon separates individual directories.

When you execute:

```bash
ls
```

The shell searches directories in `PATH` to locate the executable.

Display each directory on a separate line:

```bash
printf '%s\n' "${PATH//:/\\n}"
```

Add a directory to PATH for the current shell:

```bash
export PATH="$PATH:$HOME/scripts"
```

A safer way to place a user-controlled directory before system directories is:

```bash
export PATH="$HOME/scripts:$PATH"
```

Be careful when adding directories to `PATH`. If an untrusted directory contains an executable with the same name as a trusted command, it may be executed instead.

### Understanding Temporary and Persistent Environment Variables

Environment variables can be configured temporarily or persistently.

**Temporary Variables**

A variable exported from an interactive shell is generally available to its child processes.

Example:

```bash
export APP_MODE="development"
```

The variable normally disappears when the shell session ends unless it is configured elsewhere.

**Persistent User Variables**

User-specific shell configuration can be stored in files such as:

```text
~/.bashrc
~/.bash_profile
~/.profile
```

For example, add this line to an appropriate Bash startup file:

```bash
export APP_MODE="production"
```

Reload the relevant configuration:

```bash
source ~/.bashrc
```

The exact startup file depends on whether the shell is interactive, login, or non-login.

**System-Wide Environment Variables**

Some distributions support system-wide environment configuration through:

```text
/etc/environment
```

This file is not a Bash script.

Example:

```text
APP_MODE=production
APP_VERSION=1.0
```

Do not use Bash syntax such as `export` in `/etc/environment`.

System-wide environment settings may require a new login session to take effect.

### Understanding Environment Variables in Scripts

Environment variables allow scripts to adapt to different users and systems.

Example:

```bash
#!/usr/bin/env bash

echo "User: $USER"
echo "Home: $HOME"
echo "Shell: $SHELL"
echo "Path: $PATH"
```

A script can also provide default values when an environment variable is missing.

Example:

```bash
APP_ENV="${APP_ENV:-development}"

echo "Application environment: $APP_ENV"
```

If `APP_ENV` is unset or empty, the script uses `development`.

### Understanding Unsetting Environment Variables

Use `unset` to remove an exported variable from the current shell environment.

Example:

```bash
export APP_MODE="production"

unset APP_MODE
```

Verify its removal:

```bash
printenv APP_MODE
```

The command normally produces no output when the variable is unset.

---

## Understanding Quoting and Expansion

Quoting and expansion are fundamental Bash features.

They determine how the shell interprets spaces, special characters, variables, commands, and patterns.

Incorrect quoting is a common source of shell scripting bugs and security vulnerabilities.

### Understanding Single Quotes

Single quotes preserve the literal meaning of almost every character inside them.

Example:

```bash
name="Linux"

echo '$name'
```

Output:

```text
$name
```

The variable is not expanded.

Another example:

```bash
echo 'This is a $HOME variable'
```

Output:

```text
This is a $HOME variable
```

Single quotes are useful when text must be interpreted literally.

A single quote cannot appear directly inside a single-quoted string. It must be handled by closing the quote, escaping the character, and reopening the quote.

### Understanding Double Quotes

Double quotes preserve most special characters while allowing selected expansions.

Example:

```bash
name="Linux"

echo "Hello, $name"
```

Output:

```text
Hello, Linux
```

Inside double quotes, Bash supports:

- Variable expansion.
- Command substitution.
- Arithmetic expansion.
- Certain backslash escape sequences.

Example:

```bash
echo "Current directory: $PWD"
```

Double quotes are generally recommended when expanding variables, especially when values may contain spaces or special characters.

### Understanding Unquoted Text

Unquoted text is subject to several shell expansions.

These include:

- Parameter expansion.
- Command substitution.
- Arithmetic expansion.
- Word splitting.
- Filename expansion.

Example:

```bash
name="Linux Administration"

echo $name
```

The shell may split the expanded value into multiple words.

Prefer:

```bash
echo "$name"
```

This preserves the value as a single argument.

### Understanding Backslash Escaping

The backslash character can prevent the shell from interpreting the next character specially.

Example:

```bash
echo \$HOME
```

Output:

```text
$HOME
```

Inside double quotes, backslash has special behavior for selected characters.

Example:

```bash
echo "Price: \$50"
```

Output:

```text
Price: $50
```

### Understanding Variable Expansion

Variable expansion replaces a variable reference with its value.

Example:

```bash
name="RootBound"

echo "$name"
```

Bash also supports more advanced parameter expansion.

**Default Value**

Use a default value if a variable is unset or empty:

```bash
name="${NAME:-Guest}"

echo "$name"
```

**Default Value Only When Unset**

```bash
name="${NAME-Guest}"
```

This uses `Guest` only when `NAME` is unset.

**Assign a Default Value**

```bash
name="${NAME:=Guest}"
```

If `NAME` is unset or empty, Bash assigns `Guest` to it.

**Display an Error if a Variable Is Unset or Empty**

```bash
name="${NAME:?NAME is required}"
```

This can be useful when a required configuration value is missing.

**Use an Alternative Value**

```bash
name="${NAME:+Configured}"
```

If `NAME` is set and non-empty, the result is `Configured`.

### Understanding String Length Expansion

Use `${#variable}` to obtain the length of a variable's value.

Example:

```bash
name="Linux"

echo "${#name}"
```

Output:

```text
5
```

This is useful for validating user input and processing text.

### Understanding Substring Expansion

Bash supports extracting portions of a string.

Syntax:

```bash
${variable:offset:length}
```

Example:

```bash
text="Linux Administration"

echo "${text:0:5}"
```

Output:

```text
Linux
```

Extract the remaining text from a specified position:

```bash
echo "${text:6}"
```

Output:

```text
Administration
```

Offsets are zero-based.

### Understanding Command Substitution

Command substitution allows the output of a command to be stored in a variable or used inside another command.

The recommended syntax is:

```bash
$(command)
```

Example:

```bash
current_date=$(date)

echo "$current_date"
```

Another example:

```bash
hostname=$(hostname)

echo "System: $hostname"
```

Older backtick syntax is also supported:

```bash
current_date=`date`
```

However, `$()` is generally preferred because it is easier to read and supports nesting more clearly.

Command substitution removes trailing newline characters from command output.

### Understanding Arithmetic Expansion

Bash supports arithmetic expansion using:

```bash
$((expression))
```

Example:

```bash
a=10
b=5

result=$((a + b))

echo "$result"
```

Output:

```text
15
```

Other examples:

```bash
echo "$((10 - 5))"
echo "$((10 * 5))"
echo "$((10 / 5))"
echo "$((10 % 3))"
```

Arithmetic expansion uses integer arithmetic in Bash.

### Understanding Filename Expansion (Globbing)

Filename expansion allows patterns to match filenames.

Common wildcard characters include:

| Pattern | Description |
|---|---|
| `*` | Matches zero or more characters. |
| `?` | Matches exactly one character. |
| `[abc]` | Matches one character from the specified set. |
| `[a-z]` | Matches one character within a range. |
| `[!abc]` | Matches one character not in the specified set. |

Examples:

Display all `.txt` files:

```bash
ls *.txt
```

Display files beginning with `log`:

```bash
ls log*
```

Display files with a single character before `.txt`:

```bash
ls ?.txt
```

Find files beginning with either `a`, `b`, or `c`:

```bash
ls [abc]*
```

These patterns are expanded by the shell before the command receives its arguments.

### Understanding Brace Expansion

Brace expansion generates multiple strings from a pattern.

Example:

```bash
echo file{1,2,3}.txt
```

Output:

```text
file1.txt file2.txt file3.txt
```

Create multiple directories:

```bash
mkdir -p project/{src,bin,logs,backup}
```

Generate a sequence:

```bash
echo {1..5}
```

Output:

```text
1 2 3 4 5
```

Generate a sequence with a step:

```bash
echo {0..10..2}
```

Output:

```text
0 2 4 6 8 10
```

### Understanding Process Substitution

Process substitution allows command output or input to be treated as a file-like path.

Bash supports:

```bash
<(command)
```

and:

```bash
>(command)
```

Example:

```bash
diff <(sort file1.txt) <(sort file2.txt)
```

This compares the sorted output of two files without creating separate temporary files manually.

Process substitution is a Bash feature and is not available in every POSIX shell.

### Understanding Here Documents

A here document provides multiline input directly to a command.

Example:

```bash
cat <<EOF
Welcome to RootBound.
Learning Linux step by step.
Today we are studying Bash.
EOF
```

The content is passed to `cat` through standard input.

A quoted delimiter prevents parameter and command expansion:

```bash
name="Linux"

cat <<'EOF'
Hello, $name
EOF
```

Output:

```text
Hello, $name
```

Here documents are useful for generating configuration files and passing multiline data to commands.

### Understanding Here Strings

A here string passes a single string to a command through standard input.

Example:

```bash
grep "Linux" <<< "Linux Shell Programming"
```

Output:

```text
Linux Shell Programming
```

Here strings are a Bash feature and are not part of the POSIX shell standard.

---

## Working with User Input and Output

### Understanding Standard Input, Output, and Error

Linux processes normally use three standard data streams.

| Stream | File Descriptor | Description |
|---|---:|---|
| Standard Input | 0 | Receives input. |
| Standard Output | 1 | Displays normal output. |
| Standard Error | 2 | Displays error messages. |

These streams allow scripts to interact with users and other programs.

### Displaying Output with echo

The `echo` command displays text.

Example:

```bash
echo "Hello, Linux!"
```

Display a variable:

```bash
name="RootBound"

echo "Project: $name"
```

The `-n` option prevents the normal trailing newline:

```bash
echo -n "Enter your name: "
```

Although `echo` is convenient, its handling of escape sequences and options can vary between implementations.

For more predictable output, `printf` is often preferred.

### Displaying Output with printf

The `printf` command provides formatted output.

Example:

```bash
printf "Hello, Linux!\n"
```

Display multiple variables:

```bash
name="Linux"
version="6"

printf "Operating System: %s\n" "$name"
printf "Kernel Version: %s\n" "$version"
```

Common format specifiers include:

| Specifier | Description |
|---|---|
| `%s` | String |
| `%d` | Signed decimal integer |
| `%f` | Floating-point value |
| `%c` | Character |
| `%x` | Hexadecimal integer |
| `%o` | Octal integer |
| `%%` | Literal percent sign |

Example:

```bash
name="RootBound"
count=5

printf "Project: %s\nTasks: %d\n" "$name" "$count"
```

`printf` is particularly useful when generating reports and structured output.

### Reading User Input with read

The `read` command receives input from standard input.

Example:

```bash
#!/usr/bin/env bash

echo "Enter your name:"
read name

echo "Hello, $name!"
```

You can combine the prompt and input:

```bash
read -p "Enter your name: " name

echo "Welcome, $name!"
```

The `-r` option prevents backslash interpretation and is generally recommended for ordinary text input.

Example:

```bash
read -r -p "Enter your username: " username
```

### Reading Multiple Values

You can read multiple values into separate variables.

Example:

```bash
read -r -p "Enter your first and last name: " first_name last_name

echo "First name: $first_name"
echo "Last name: $last_name"
```

The input is divided according to the shell's `IFS` setting.

If there are more words than variables, the final variable receives the remaining input.

### Reading Passwords Securely

The `-s` option prevents entered characters from being displayed.

Example:

```bash
read -r -s -p "Enter password: " password

echo
echo "Password received."
```

The password is not echoed to the terminal.

However, storing sensitive data in shell variables does not make it fully secure. Avoid exposing secrets through command-line arguments, debug output, logs, or environment variables.

### Reading Input with a Timeout

The `-t` option sets a timeout for input.

Example:

```bash
if read -r -t 10 -p "Enter your name: " name; then
    echo "Hello, $name!"
else
    echo
    echo "Input timed out."
fi
```

The script waits up to ten seconds for input.

### Reading Input into an Array

The `-a` option allows input to be assigned to an indexed array.

Example:

```bash
read -r -a servers -p "Enter server names: "

printf '%s\n' "${servers[@]}"
```

### Reading Input from a File

You can use `read` to process files line by line.

Example:

```bash
while IFS= read -r line; do
    printf '%s\n' "$line"
done < input.txt
```

Important details:

- `IFS=` prevents unwanted leading and trailing whitespace removal.
- `-r` prevents backslash interpretation.
- The redirection supplies the file as standard input.

This is a common and reliable pattern for processing text files.

### Understanding Output Redirection

Shell scripts can redirect output to files.

Overwrite a file:

```bash
echo "System Report" > report.txt
```

Append output to a file:

```bash
echo "New Entry" >> report.txt
```

Redirect standard output:

```bash
command > output.txt
```

Redirect standard error:

```bash
command 2> errors.txt
```

Redirect both standard output and standard error:

```bash
command > output.txt 2>&1
```

The order of redirections matters.

A Bash-specific alternative is:

```bash
command &> output.txt
```

### Understanding Input Redirection

Input can be read from a file instead of the terminal.

Example:

```bash
sort < names.txt
```

The file is connected to the command's standard input.

### Understanding Pipelines in Scripts

A pipeline sends the standard output of one command to the standard input of another command.

Example:

```bash
ps aux | grep nginx
```

Another example:

```bash
journalctl -p err | wc -l
```

This counts journal entries matching the selected error priority.

Pipelines allow scripts to combine small commands into more complex operations.

### Understanding the tee Command

The `tee` command reads standard input and writes it to both standard output and one or more files.

Example:

```bash
echo "System check completed" | tee report.txt
```

Append instead of overwrite:

```bash
echo "Another system check" | tee -a report.txt
```

Capture both normal output and errors:

```bash
command 2>&1 | tee command.log
```

The `tee` command is useful when script output must be displayed and saved simultaneously.

---

## Understanding Operators and Expressions

### What Are Operators?

Operators are symbols or keywords used to perform operations on values and variables.

Bash supports several types of operators, including:

- Arithmetic operators.
- Comparison operators.
- Logical operators.
- String operators.
- File test operators.
- Assignment operators.

Operators are essential for calculations and conditional decisions.

### Understanding Arithmetic Operators

Bash supports arithmetic expressions using integer values.

| Operator | Description | Example |
|---|---|---|
| `+` | Addition | `10 + 5` |
| `-` | Subtraction | `10 - 5` |
| `*` | Multiplication | `10 * 5` |
| `/` | Integer division | `10 / 5` |
| `%` | Modulus | `10 % 3` |
| `**` | Exponentiation | `2 ** 3` |
| `++` | Increment | `count++` |
| `--` | Decrement | `count--` |

Example:

```bash
a=10
b=5

echo "$((a + b))"
echo "$((a - b))"
echo "$((a * b))"
echo "$((a / b))"
echo "$((a % b))"
```

Bash arithmetic uses integer operations. For floating-point calculations, tools such as `awk` or `bc` can be used.

Example with `bc`:

```bash
echo "10 / 3" | bc -l
```

### Understanding Arithmetic Commands

Bash provides the `(( ))` arithmetic command.

Example:

```bash
count=10

((count++))

echo "$count"
```

Output:

```text
11
```

You can also use arithmetic assignment:

```bash
((count += 5))
```

Or:

```bash
((count *= 2))
```

The arithmetic command returns an exit status based on the evaluated expression.

If the expression evaluates to zero, the command returns a non-zero status.

This behavior matters when arithmetic commands are used with `set -e`.

### Understanding Comparison Operators

Bash supports numeric comparisons.

Inside `[[ ]]` or `[ ]`, common numeric operators include:

| Operator | Description |
|---|---|
| `-eq` | Equal |
| `-ne` | Not equal |
| `-gt` | Greater than |
| `-ge` | Greater than or equal |
| `-lt` | Less than |
| `-le` | Less than or equal |

Example:

```bash
a=10
b=5

if [[ "$a" -gt "$b" ]]; then
    echo "a is greater than b"
fi
```

Inside Bash arithmetic expressions, comparison operators can also be used:

```bash
if (( a > b )); then
    echo "a is greater than b"
fi
```

### Understanding String Operators

String comparisons are commonly performed using `[[ ]]`.

| Operator | Description |
|---|---|
| `==` | Strings are equal |
| `!=` | Strings are not equal |
| `<` | Lexicographically less than |
| `>` | Lexicographically greater than |
| `-z` | String is empty |
| `-n` | String is not empty |

Example:

```bash
name="Linux"

if [[ "$name" == "Linux" ]]; then
    echo "Operating system matched."
fi
```

Check whether a variable is empty:

```bash
if [[ -z "$name" ]]; then
    echo "Name is empty."
fi
```

Check whether it contains a value:

```bash
if [[ -n "$name" ]]; then
    echo "Name is not empty."
fi
```

When using `<` and `>` in `[[ ]]`, the comparison is lexical and may be affected by locale settings.

### Understanding Logical Operators

Logical operators combine conditions.

| Operator | Description |
|---|---|
| `&&` | Logical AND |
| `||` | Logical OR |
| `!` | Logical NOT |

Example using AND:

```bash
age=25
country="Germany"

if [[ "$age" -ge 18 && "$country" == "Germany" ]]; then
    echo "Conditions satisfied."
fi
```

Example using OR:

```bash
if [[ "$age" -lt 18 || "$country" != "Germany" ]]; then
    echo "At least one condition is true."
fi
```

Example using NOT:

```bash
if ! [[ "$age" -lt 18 ]]; then
    echo "Age is not below 18."
fi
```

### Understanding File Test Operators

Bash provides file test operators to inspect files and directories.

| Operator | Description |
|---|---|
| `-e` | Path exists |
| `-f` | Regular file exists |
| `-d` | Directory exists |
| `-L` | Symbolic link exists |
| `-r` | File is readable |
| `-w` | File is writable |
| `-x` | File is executable |
| `-s` | File exists and has a size greater than zero |
| `-b` | Block device exists |
| `-c` | Character device exists |
| `-p` | Named pipe exists |
| `-S` | Socket exists |
| `-O` | File is owned by the effective user |
| `-G` | File is owned by the effective group |

Example:

```bash
file="report.txt"

if [[ -f "$file" ]]; then
    echo "File exists."
else
    echo "File does not exist."
fi
```

Check a directory:

```bash
if [[ -d "/home/user" ]]; then
    echo "Directory exists."
fi
```

Check file permissions:

```bash
if [[ -r "report.txt" ]]; then
    echo "File is readable."
fi
```

### Understanding Assignment Operators

Bash supports several assignment forms.

Basic assignment:

```bash
count=10
```

Arithmetic assignment:

```bash
((count += 5))
((count -= 2))
((count *= 3))
```

Parameter-based assignment:

```bash
name="${USER:-unknown}"
```

Assignment is different from comparison.

For example:

```bash
name="Linux"
```

assigns a value.

Whereas:

```bash
[[ "$name" == "Linux" ]]
```

compares two values.

### Understanding Operator Precedence

Expressions may contain multiple operators.

Bash follows defined precedence rules when evaluating arithmetic expressions.

Use parentheses to make the intended order clear.

Example:

```bash
result=$((10 + 5 * 2))
```

Output:

```text
20
```

Using parentheses:

```bash
result=$(((10 + 5) * 2))
```

Output:

```text
30
```

Clear expressions make scripts easier to read and maintain.

---

## Working with Conditional Statements

### Understanding Conditional Statements

Conditional statements allow scripts to execute different commands depending on whether a condition is true or false.

They are commonly used to:

- Validate user input.
- Check file existence.
- Verify service status.
- Compare values.
- Control system operations.
- Handle errors.
- Select between different execution paths.

Bash provides `if`, `elif`, `else`, and `case` for conditional execution.

### Understanding the if Statement

The `if` statement executes commands when a condition succeeds.

Syntax:

```bash
if condition; then
    commands
fi
```

Example:

```bash
#!/usr/bin/env bash

number=10

if [[ "$number" -gt 5 ]]; then
    echo "Number is greater than 5."
fi
```

The `fi` keyword marks the end of the conditional statement.

### Understanding if-else Statements

The `else` block executes when the condition is false.

Example:

```bash
number=3

if [[ "$number" -gt 5 ]]; then
    echo "Number is greater than 5."
else
    echo "Number is not greater than 5."
fi
```

### Understanding if-elif-else Statements

The `elif` keyword allows multiple conditions to be checked.

Example:

```bash
number=10

if [[ "$number" -gt 10 ]]; then
    echo "Number is greater than 10."
elif [[ "$number" -eq 10 ]]; then
    echo "Number is equal to 10."
else
    echo "Number is less than 10."
fi
```

Bash checks conditions in order and executes the first matching branch.

### Understanding Nested Conditions

Conditional statements can be placed inside other conditional statements.

Example:

```bash
#!/usr/bin/env bash

read -r -p "Enter your username: " username

if [[ -n "$username" ]]; then
    if [[ "$username" == "admin" ]]; then
        echo "Welcome, administrator."
    else
        echo "Welcome, $username."
    fi
else
    echo "Username cannot be empty."
fi
```

Nested conditions are useful when a decision depends on multiple stages of validation.

However, deeply nested conditions can make scripts difficult to maintain.

### Understanding the case Statement

The `case` statement is useful when comparing one value against multiple patterns.

Syntax:

```bash
case "$variable" in
    pattern1)
        commands
        ;;
    pattern2)
        commands
        ;;
    *)
        default_commands
        ;;
esac
```

Example:

```bash
#!/usr/bin/env bash

read -r -p "Enter a choice (start/stop/restart): " action

case "$action" in
    start)
        echo "Starting service..."
        ;;
    stop)
        echo "Stopping service..."
        ;;
    restart)
        echo "Restarting service..."
        ;;
    *)
        echo "Invalid choice."
        ;;
esac
```

The `;;` operator terminates a matching branch.

The `*` pattern acts as a default branch.

### Understanding Pattern Matching in case

The `case` statement supports shell patterns.

Example:

```bash
file="report.txt"

case "$file" in
    *.txt)
        echo "Text file."
        ;;
    *.log)
        echo "Log file."
        ;;
    *.sh)
        echo "Shell script."
        ;;
    *)
        echo "Unknown file type."
        ;;
esac
```

You can also combine patterns:

```bash
case "$answer" in
    y|Y|yes|YES)
        echo "Confirmed."
        ;;
    n|N|no|NO)
        echo "Cancelled."
        ;;
    *)
        echo "Invalid response."
        ;;
esac
```

### Understanding the test Command

Bash provides several ways to evaluate conditions.

Traditional test syntax:

```bash
test -f report.txt
```

Equivalent bracket syntax:

```bash
[ -f report.txt ]
```

Bash also supports:

```bash
[[ -f report.txt ]]
```

The `[[ ]]` construct is a Bash keyword with additional features, including safer handling of many string operations and pattern matching.

For Bash scripts, `[[ ]]` is generally preferred for conditional tests.

Remember that `[ ... ]` requires spaces around its contents.

Correct:

```bash
[ -f report.txt ]
```

Incorrect:

```bash
[-f report.txt]
```

### Understanding Regular Expression Conditions

Bash supports regular expression matching through `[[ ]]` and the `=~` operator.

Example:

```bash
email="user@example.com"

if [[ "$email" =~ ^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}$ ]]; then
    echo "Email format looks valid."
else
    echo "Invalid email format."
fi
```

The right-hand regular expression is interpreted as a regular expression rather than an ordinary string when it is not quoted.

This example performs a basic format check. It does not guarantee that the email address exists or can receive messages.

### Understanding Command-Based Conditions

A condition can also be based on the exit status of a command.

Example:

```bash
if ping -c 1 -W 2 192.168.1.1 > /dev/null 2>&1; then
    echo "Host responded."
else
    echo "Host did not respond."
fi
```

The condition succeeds when the command returns exit status `0`.

This pattern is useful for checking:

- Service availability.
- File operations.
- Network connectivity.
- Command execution.
- Package installation.
- System configuration.

---

## Working with Loops

### Understanding Loops

Loops allow scripts to execute a group of commands repeatedly.

They are useful for:

- Processing multiple files.
- Managing multiple users.
- Checking several servers.
- Performing repeated calculations.
- Monitoring system resources.
- Automating repetitive tasks.

Bash provides several loop structures:

- `for`
- `while`
- `until`
- Nested loops

### Understanding the for Loop

The `for` loop iterates over a list of values.

Syntax:

```bash
for variable in list; do
    commands
done
```

Example:

```bash
for name in Linux Bash RootBound; do
    echo "$name"
done
```

Output:

```text
Linux
Bash
RootBound
```

The variable receives each value during iteration.

### Iterating Over Files

A `for` loop can process files matching a filename pattern.

Example:

```bash
for file in *.txt; do
    if [[ -f "$file" ]]; then
        echo "Processing: $file"
    fi
done
```

The file test prevents an unmatched pattern from being treated as a valid file.

For more advanced file processing, especially when filenames may contain unusual characters, use `find` with null-delimited output.

Example:

```bash
while IFS= read -r -d '' file; do
    printf 'Processing: %s\n' "$file"
done < <(find . -type f -name '*.txt' -print0)
```

### Understanding C-Style for Loops

Bash supports C-style `for` loops using arithmetic expressions.

Syntax:

```bash
for (( initialization; condition; increment )); do
    commands
done
```

Example:

```bash
for ((i = 1; i <= 5; i++)); do
    echo "Number: $i"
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

This form is particularly useful for numeric iterations.

### Understanding the while Loop

The `while` loop executes commands as long as a condition remains true.

Syntax:

```bash
while condition; do
    commands
done
```

Example:

```bash
count=1

while [[ "$count" -le 5 ]]; do
    echo "Count: $count"
    ((count++))
done
```

The loop stops when the condition becomes false.

### Understanding the until Loop

The `until` loop continues executing commands until its condition becomes true.

Example:

```bash
count=1

until [[ "$count" -gt 5 ]]; do
    echo "Count: $count"
    ((count++))
done
```

This loop produces the same sequence as the previous example but uses the opposite condition.

### Understanding Infinite Loops

An infinite loop continues until it is explicitly interrupted or terminated.

Example:

```bash
while true; do
    echo "Monitoring system..."
    sleep 5
done
```

The `sleep` command pauses execution for five seconds between iterations.

Stop the loop using:

```text
Ctrl + C
```

Infinite loops are commonly used in monitoring scripts and long-running processes.

However, they should include appropriate delays, signal handling, and termination conditions to avoid unnecessary resource consumption.

### Understanding break

The `break` command terminates the current loop immediately.

Example:

```bash
for number in {1..10}; do
    if [[ "$number" -eq 5 ]]; then
        break
    fi

    echo "$number"
done
```

Output:

```text
1
2
3
4
```

### Understanding continue

The `continue` command skips the remaining commands in the current iteration and moves to the next iteration.

Example:

```bash
for number in {1..5}; do
    if [[ "$number" -eq 3 ]]; then
        continue
    fi

    echo "$number"
done
```

Output:

```text
1
2
4
5
```

### Understanding Nested Loops

A nested loop is a loop inside another loop.

Example:

```bash
for row in {1..3}; do
    for column in {1..3}; do
        echo "Row: $row, Column: $column"
    done
done
```

Nested loops are useful when processing multidimensional data or combining multiple sets of values.

### Understanding Looping Through Arrays

Arrays can be processed using `for` loops.

Example:

```bash
servers=("web01" "web02" "db01")

for server in "${servers[@]}"; do
    echo "Checking server: $server"
done
```

Using `"${servers[@]}"` preserves each array element as a separate argument, including elements containing spaces.

### Reading Files with Loops

A common pattern for processing text files is:

```bash
while IFS= read -r line || [[ -n "$line" ]]; do
    echo "$line"
done < input.txt
```

The additional condition processes a final line that does not end with a newline character.

Avoid using:

```bash
cat input.txt | while read line
```

when you need variable changes made inside the loop to remain available in the current shell.

In many Bash configurations, a loop executed as part of a pipeline runs in a subshell.

Using input redirection avoids that issue:

```bash
count=0

while IFS= read -r line; do
    ((count += 1))
done < input.txt

echo "Total lines: $count"
```

### Understanding Loop Control with break and continue Levels

Bash allows `break` and `continue` to operate on multiple nested loop levels.

Example:

```bash
for row in {1..3}; do
    for column in {1..3}; do
        if [[ "$column" -eq 2 ]]; then
            break 2
        fi

        echo "$row $column"
    done
done
```

`break 2` exits two levels of nested loops.

Similarly:

```bash
continue 2
```

continues the outer loop.

---

## Working with Functions

### Understanding Functions

A function is a reusable block of commands that performs a specific task.

Functions help organize scripts into smaller and more manageable components.

They are useful for:

- Avoiding repeated code.
- Improving readability.
- Separating responsibilities.
- Simplifying testing.
- Reusing common operations.
- Organizing complex scripts.

### Defining a Function

Bash supports multiple function declaration forms.

Example:

```bash
function greet {
    echo "Hello, Linux!"
}
```

Another valid form:

```bash
greet() {
    echo "Hello, Linux!"
}
```

The second form is commonly used in Bash scripts and is also compatible with POSIX shell function syntax.

### Calling a Function

After defining a function, call it using its name.

Example:

```bash
#!/usr/bin/env bash

greet() {
    echo "Welcome to Shell Programming."
}

greet
```

Output:

```text
Welcome to Shell Programming.
```

Functions must be defined before they are called during normal sequential script execution.

### Passing Arguments to Functions

Functions can receive positional arguments just like scripts.

Example:

```bash
greet() {
    echo "Hello, $1!"
}

greet "Linux"
```

Output:

```text
Hello, Linux!
```

Inside a function:

- `$1` represents the first argument.
- `$2` represents the second argument.
- `$#` represents the number of arguments.
- `"$@"` represents all arguments individually.
- `$?` represents the previous command's exit status.

Example:

```bash
show_user() {
    echo "Username: $1"
    echo "Role: $2"
}

show_user "admin" "administrator"
```

### Understanding Local Variables in Functions

Variables inside functions are global by default unless declared with `local`.

Example:

```bash
show_message() {
    local message="Hello from function"

    echo "$message"
}

show_message
```

The variable is local to the function's scope.

This helps avoid accidental changes to variables elsewhere in the script.

### Returning Values from Functions

Bash functions use `return` to provide an exit status.

Example:

```bash
check_number() {
    if (( $1 > 10 )); then
        return 0
    else
        return 1
    fi
}

if check_number 15; then
    echo "Number is greater than 10."
else
    echo "Number is not greater than 10."
fi
```

The `return` command normally returns an integer status between `0` and `255`.

By convention:

- `0` indicates success.
- A non-zero value indicates failure or another condition.

### Understanding Function Output

If a function needs to produce a text or numeric result, it commonly writes the result to standard output.

Example:

```bash
get_hostname() {
    hostname
}

server_name=$(get_hostname)

echo "Server: $server_name"
```

This uses command substitution to capture the function's output.

Remember that command substitution creates a command execution context and removes trailing newlines.

### Understanding Function Exit Status

A function's exit status is normally the status of its last executed command unless it explicitly uses `return`.

Example:

```bash
check_file() {
    [[ -f "$1" ]]
}

if check_file "report.txt"; then
    echo "File exists."
else
    echo "File does not exist."
fi
```

This is a convenient way to build reusable tests.

### Understanding Recursive Functions

A recursive function calls itself.

Example:

```bash
countdown() {
    local number=$1

    if (( number <= 0 )); then
        echo "Done!"
        return
    fi

    echo "$number"

    countdown "$((number - 1))"
}

countdown 5
```

Output:

```text
5
4
3
2
1
Done!
```

Recursive functions should have a termination condition to prevent uncontrolled recursion.

### Understanding Function Libraries

Bash allows functions to be stored in separate files and loaded using `source`.

Example file:

```bash
# utilities.sh

log_message() {
    printf '[INFO] %s\n' "$1"
}

show_date() {
    date
}
```

Load the functions:

```bash
source ./utilities.sh

log_message "System check started"
show_date
```

This approach allows multiple scripts to reuse common functions.

Only source trusted files because sourced commands execute in the current shell environment.

---

## Working with Command-Line Arguments

### Understanding Command-Line Arguments

Command-line arguments allow users to provide input when starting a script.

They make scripts more flexible because users can control their behavior without editing the script itself.

For example:

```bash
./backup.sh /home/user /var/backups
```

The script receives two arguments:

- `/home/user`
- `/var/backups`

### Understanding Positional Parameters

Bash provides special variables for accessing command-line arguments.

| Variable | Description |
|---|---|
| `$0` | Script name or invocation path. |
| `$1` | First positional argument. |
| `$2` | Second positional argument. |
| `$3` | Third positional argument. |
| `${10}` | Tenth positional argument. |
| `$#` | Number of positional arguments. |
| `$@` | All positional arguments. |
| `$*` | All positional arguments combined. |

For arguments numbered ten or higher, use braces.

Example:

```bash
echo "${10}"
```

### Accessing Command-Line Arguments

Example:

```bash
#!/usr/bin/env bash

echo "Script: $0"
echo "First argument: $1"
echo "Second argument: $2"
echo "Total arguments: $#"
```

Execute:

```bash
./script.sh Linux Bash
```

Output:

```text
Script: ./script.sh
First argument: Linux
Second argument: Bash
Total arguments: 2
```

### Understanding $@ and $*

Both `$@` and `$*` represent positional arguments, but they behave differently when quoted.

**Using "$@"**

Each argument remains a separate word.

Example:

```bash
for argument in "$@"; do
    echo "$argument"
done
```

If the script receives:

```bash
./script.sh "Linux Administration" Bash
```

The loop processes two arguments:

```text
Linux Administration
Bash
```

**Using "$*"**

All positional arguments are combined into one string, separated by the first character of `IFS`.

Example:

```bash
echo "$*"
```

For most argument-processing tasks, `"$@"` is the preferred form because it preserves individual arguments.

### Understanding the shift Command

The `shift` command removes positional parameters from the beginning of the argument list.

Example:

```bash
#!/usr/bin/env bash

while (( $# > 0 )); do
    echo "Argument: $1"
    shift
done
```

Execute:

```bash
./script.sh one two three
```

Output:

```text
Argument: one
Argument: two
Argument: three
```

`shift 2` removes the first two positional parameters.

This is useful when parsing command-line options manually.

### Validating Required Arguments

Scripts should validate required arguments before performing operations.

Example:

```bash
#!/usr/bin/env bash

if (( $# < 1 )); then
    echo "Usage: $0 <filename>" >&2
    exit 1
fi

filename=$1

echo "Selected file: $filename"
```

The script exits when the required argument is missing.

### Understanding getopts

`getopts` is a Bash built-in used to parse short command-line options.

For example:

```bash
./script.sh -u admin -p 8080
```

A script can process these options as follows:

```bash
#!/usr/bin/env bash

while getopts ":u:p:" option; do
    case "$option" in
        u)
            username=$OPTARG
            ;;
        p)
            port=$OPTARG
            ;;
        :)
            echo "Option -$OPTARG requires an argument." >&2
            exit 1
            ;;
        \?)
            echo "Invalid option: -$OPTARG" >&2
            exit 1
            ;;
    esac
done

echo "Username: ${username:-not provided}"
echo "Port: ${port:-not provided}"
```

In the option string:

- `u:` means `-u` requires an argument.
- `p:` means `-p` requires an argument.
- The leading `:` enables custom handling of missing arguments.

### Understanding OPTIND and OPTARG

`getopts` uses special variables.

| Variable | Description |
|---|---|
| `OPTIND` | Index of the next argument to be processed. |
| `OPTARG` | Value associated with the current option. |

These variables are useful when parsing arguments and separating options from remaining positional parameters.

After processing options, remaining arguments can be accessed using:

```bash
shift "$((OPTIND - 1))"
```

Then:

```bash
echo "$@"
```

### Understanding Long Options

Bash `getopts` handles short options such as:

```text
-u
-p
-h
```

It does not directly provide general long-option parsing such as:

```text
--username
--port
--help
```

Long options can be handled using a manual `case` loop or an external argument-parsing utility.

Example:

```bash
#!/usr/bin/env bash

while (( $# > 0 )); do
    case "$1" in
        --username)
            username=$2
            shift 2
            ;;
        --port)
            port=$2
            shift 2
            ;;
        --help)
            echo "Usage: $0 --username NAME --port PORT"
            exit 0
            ;;
        *)
            echo "Unknown argument: $1" >&2
            exit 1
            ;;
    esac
done

echo "Username: ${username:-not provided}"
echo "Port: ${port:-not provided}"
```

A production-quality parser should also validate that options requiring values actually receive them.

---

## Understanding Exit Status and Error Handling

### Understanding Exit Status

Every command executed by a shell returns an exit status.

The exit status is an integer that indicates whether the command completed successfully.

By convention:

| Exit Status | Meaning |
|---:|---|
| `0` | Success |
| Non-zero | Failure or another condition |

The exact meaning of non-zero values depends on the command.

### Accessing the Previous Exit Status

Bash stores the exit status of the most recently executed command in `$?`.

Example:

```bash
ls /home

echo "$?"
```

If the command succeeds, the output is usually:

```text
0
```

If the command fails, it returns a non-zero status.

Check a command's result immediately because executing another command changes `$?`.

### Using Exit Status in Conditional Statements

You can use a command directly in an `if` statement.

Example:

```bash
if mkdir test-directory; then
    echo "Directory created successfully."
else
    echo "Failed to create directory."
fi
```

This is generally preferable to manually checking `$?` after a command.

### Understanding the exit Command

The `exit` command terminates the current shell or script.

Successful exit:

```bash
exit 0
```

Unsuccessful exit:

```bash
exit 1
```

A script should use meaningful exit statuses so that other programs can understand its result.

### Understanding return in Functions

The `return` command terminates a function and sets its exit status.

Example:

```bash
check_user() {
    if [[ "$1" == "admin" ]]; then
        return 0
    fi

    return 1
}
```

Use `return` inside functions.

Use `exit` when the entire script should terminate.

### Understanding Logical Command Lists

Bash provides operators for executing commands based on exit status.

**AND Operator (`&&`)**

The next command runs only if the previous command succeeds.

Example:

```bash
mkdir backup && echo "Backup directory created."
```

**OR Operator (`||`)**

The next command runs only if the previous command fails.

Example:

```bash
mkdir backup || echo "Failed to create directory."
```

**Combining Both**

```bash
mkdir backup && echo "Success" || echo "Failure"
```

Be careful with mixed `&&` and `||` expressions because they are evaluated from left to right within the same precedence level.

For more complex logic, use an explicit `if` statement.

### Understanding set -e

The `set -e` option requests that Bash exit when a command fails in certain contexts.

Example:

```bash
#!/usr/bin/env bash

set -e

mkdir backup
cp report.txt backup/

echo "Backup completed."
```

If an unhandled command failure occurs, the script may terminate before reaching the final message.

However, `set -e` has important exceptions.

For example, failures used as conditions in `if`, `while`, `until`, `&&`, `||`, and some pipeline contexts are treated differently.

It should not be considered a complete error-handling system.

Explicitly checking important command results is still recommended.

### Understanding set -u

The `set -u` option treats the use of an unset variable as an error.

Example:

```bash
#!/usr/bin/env bash

set -u

echo "$USERNAME"
```

If `USERNAME` is unset, Bash reports an error.

Use default values when variables may legitimately be absent:

```bash
echo "${USERNAME:-unknown}"
```

This option helps detect variable-name mistakes and missing configuration values.

### Understanding set -o pipefail

By default, the exit status of a pipeline is usually the exit status of its last command.

Example:

```bash
false | true
```

The pipeline may return success because the final command succeeded.

Enable `pipefail`:

```bash
set -o pipefail
```

Now the pipeline returns a non-zero status if a command in the pipeline fails, with the status of the rightmost failing command.

Example:

```bash
set -o pipefail

false | true

echo "$?"
```

Output:

```text
1
```

This is particularly useful in scripts that process data through pipelines.

### Understanding Strict Mode

A commonly used Bash configuration is:

```bash
set -euo pipefail
```

It combines:

- `-e`: Exit on many unhandled command failures.
- `-u`: Treat unset variables as errors.
- `-o pipefail`: Propagate pipeline failures.

This configuration can make scripts more robust, but it does not eliminate the need for explicit error handling.

For example, commands that are expected to fail should be handled deliberately:

```bash
if grep -q "Linux" file.txt; then
    echo "Match found."
else
    echo "No match found."
fi
```

### Understanding Error Redirection

Error messages are normally written to standard error.

You can redirect errors to a file:

```bash
command 2> errors.log
```

Append errors:

```bash
command 2>> errors.log
```

Redirect both standard output and standard error:

```bash
command > output.log 2>&1
```

This is useful for preserving diagnostic information.

### Understanding Error Handling with Functions

Functions can return non-zero statuses to indicate failure.

Example:

```bash
check_file() {
    local file=$1

    if [[ ! -f "$file" ]]; then
        echo "Error: File not found: $file" >&2
        return 1
    fi

    return 0
}

if check_file "report.txt"; then
    echo "File is available."
else
    echo "Unable to continue."
    exit 1
fi
```

Writing errors to standard error helps separate normal output from diagnostic messages.

### Understanding trap

The `trap` command allows a script to execute commands when it receives certain signals or shell events.

It is commonly used for:

- Cleaning up temporary files.
- Handling interruption signals.
- Removing temporary directories.
- Restoring resources.
- Performing cleanup before script termination.

Example:

```bash
#!/usr/bin/env bash

cleanup() {
    echo "Cleaning up..."
}

trap cleanup EXIT

echo "Script is running."
```

The cleanup function executes when the shell exits normally or through a handled exit.

### Handling Signals

A script may receive signals such as:

| Signal | Description |
|---|---|
| `SIGINT` | Interrupt signal, commonly generated by `Ctrl+C`. |
| `SIGTERM` | Requests process termination. |
| `SIGHUP` | Terminal hangup signal. |
| `SIGQUIT` | Quit signal. |
| `SIGKILL` | Forces process termination and cannot be caught. |

Example:

```bash
#!/usr/bin/env bash

cleanup() {
    echo "Termination signal received."
    exit 0
}

trap cleanup INT TERM

while true; do
    echo "Working..."
    sleep 2
done
```

`SIGKILL` cannot be handled through `trap`.

### Understanding Temporary File Cleanup

Temporary files should be removed even when a script exits unexpectedly.

Use `mktemp` to create a unique temporary file:

```bash
#!/usr/bin/env bash

temp_file=$(mktemp)

cleanup() {
    rm -f -- "$temp_file"
}

trap cleanup EXIT

echo "Temporary data" > "$temp_file"

cat "$temp_file"
```

This pattern reduces the risk of leaving temporary files behind.

For more complex scripts, use a temporary directory:

```bash
temp_dir=$(mktemp -d)

cleanup() {
    rm -rf -- "$temp_dir"
}

trap cleanup EXIT
```

Only remove paths created and controlled by your script. Avoid broad cleanup commands based on unvalidated variables.

### Understanding Pipeline Exit Statuses

Bash provides the `PIPESTATUS` array to inspect individual pipeline command statuses.

Example:

```bash
false | true

echo "${PIPESTATUS[@]}"
```

This displays the exit status of each command in the most recently executed foreground pipeline.

Important: Capture `PIPESTATUS` immediately because running another command changes its contents.

Example:

```bash
command1 | command2
statuses=("${PIPESTATUS[@]}")

printf '%s\n' "${statuses[@]}"
```

This is useful when diagnosing complex command pipelines.

---

## Debugging and Troubleshooting Shell Scripts

### Understanding Script Debugging

Debugging is the process of identifying and correcting errors in a program.

Shell scripts may fail because of:

- Incorrect syntax.
- Missing commands.
- Invalid file paths.
- Incorrect permissions.
- Undefined variables.
- Incorrect quoting.
- Unexpected input.
- Failed pipelines.
- Incorrect assumptions about the execution environment.

Debugging tools help identify the exact location and cause of these problems.

### Understanding Common Shell Script Errors

**Syntax Errors**

A syntax error occurs when Bash cannot interpret the script correctly.

Example:

```bash
if [[ "$name" == "Linux" ]]; then
    echo "Matched"
```

The closing `fi` is missing.

Correct version:

```bash
if [[ "$name" == "Linux" ]]; then
    echo "Matched"
fi
```

**Permission Errors**

A script may fail because it does not have execute permission.

Example:

```text
Permission denied
```

Fix:

```bash
chmod +x script.sh
```

**Command Not Found**

A script may attempt to execute a command that is not installed or cannot be found through `PATH`.

Inspect the command:

```bash
command -v command_name
```

**File Not Found**

A script may reference an incorrect path.

Check:

```bash
ls -l /path/to/file
```

**Variable Errors**

Incorrect variable names or unset variables may cause unexpected behavior.

Example:

```bash
username="admin"

echo "$user_name"
```

The script uses a different variable name.

### Understanding bash -n

The `-n` option checks a script for syntax errors without executing its commands.

Example:

```bash
bash -n script.sh
```

This is useful for identifying syntax problems before running a script.

It does not detect every possible logical error.

### Understanding bash -x

The `-x` option enables execution tracing.

Example:

```bash
bash -x script.sh
```

Bash displays commands as they are executed, including expanded values.

This helps identify:

- Incorrect variable values.
- Unexpected command arguments.
- Incorrect execution paths.
- Unexpected conditional results.

### Understanding set -x and set +x

You can enable debugging from inside a script.

Example:

```bash
#!/usr/bin/env bash

set -x

name="Linux"

echo "Hello, $name"

set +x

echo "Debugging disabled."
```

`set -x` enables command tracing.

`set +x` disables command tracing.

### Understanding set -v

The `set -v` option displays shell input lines as they are read.

Example:

```bash
set -v

echo "Testing script execution."
```

Unlike `set -x`, which displays commands after expansion, `set -v` displays the original input lines.

### Understanding Debugging with PS4

The `PS4` variable controls the prefix displayed by execution tracing.

Example:

```bash
PS4='+ ${BASH_SOURCE}:${LINENO}: '

set -x

echo "Debugging information"
```

This can make debugging output more informative by showing the script filename and line number.

### Understanding ShellCheck

ShellCheck is a static analysis tool for shell scripts.

It identifies common scripting problems and suggests improvements.

It can detect:

- Incorrect quoting.
- Unused variables.
- Suspicious command substitutions.
- Common syntax mistakes.
- Incorrect test expressions.
- Portability issues.
- Potential security problems.

Check whether ShellCheck is installed:

```bash
command -v shellcheck
```

Install it using the package manager for your distribution.

Run ShellCheck:

```bash
shellcheck script.sh
```

Display additional diagnostic information:

```bash
shellcheck -S style script.sh
```

ShellCheck is particularly useful for improving script quality before deployment.

### Understanding Debugging with echo and printf

Sometimes the simplest debugging method is displaying variable values.

Example:

```bash
username="admin"

echo "DEBUG: username=$username"
```

Using `printf`:

```bash
printf 'DEBUG: username=%s\n' "$username"
```

You can also inspect variable attributes:

```bash
declare -p username
```

Be careful not to print passwords, tokens, or other sensitive information.

### Understanding Logging in Shell Scripts

Instead of displaying every message directly, scripts can define logging functions.

Example:

```bash
#!/usr/bin/env bash

log_info() {
    printf '[INFO] %s\n' "$1"
}

log_warning() {
    printf '[WARNING] %s\n' "$1" >&2
}

log_error() {
    printf '[ERROR] %s\n' "$1" >&2
}

log_info "Script started."
log_warning "Disk usage is high."
log_error "Backup failed."
```

This approach creates consistent and readable diagnostic messages.

### Understanding Script Line Numbers

Bash provides the `LINENO` variable.

It identifies the current line number in the script.

Example:

```bash
echo "Current line: $LINENO"
```

It can be used in error messages:

```bash
log_error() {
    printf '[ERROR] Line %s: %s\n' "$LINENO" "$1" >&2
}
```

When used inside functions, the reported line refers to the location where the variable is expanded.

### Understanding ERR Traps

Bash supports the `ERR` trap, which can run a handler when certain commands fail.

Example:

```bash
#!/usr/bin/env bash

set -E

trap 'echo "Command failed near line $LINENO" >&2' ERR

false

echo "This may not execute."
```

The exact behavior of `ERR` traps depends on the execution context and Bash error-handling rules.

The `-E` option allows the `ERR` trap to be inherited by shell functions, command substitutions, and subshell environments in supported contexts.

An `ERR` trap is not a replacement for explicit error checking.

### Understanding Bash Syntax Checking and Script Validation

Before executing a script, perform basic validation.

Check syntax:

```bash
bash -n script.sh
```

Run static analysis:

```bash
shellcheck script.sh
```

Inspect permissions:

```bash
ls -l script.sh
```

Inspect the interpreter:

```bash
head -n 1 script.sh
```

Run with debugging:

```bash
bash -x script.sh
```

These steps help identify many common issues before a script is used in a production environment.

---

## Understanding Shell Script Best Practices

### 1. Use a Clear Shebang

Start Bash scripts with an appropriate interpreter declaration.

Recommended:

```bash
#!/usr/bin/env bash
```

This makes the intended interpreter clear and allows the system to locate Bash through `PATH`.

### 2. Use Meaningful Variable Names

Variable names should describe the information they contain.

Avoid:

```bash
x=10
y=20
```

Prefer:

```bash
disk_usage=10
memory_usage=20
```

Meaningful names make scripts easier to understand and maintain.

### 3. Quote Variable Expansions

Quote variable expansions to prevent unintended word splitting and filename expansion.

Prefer:

```bash
cp -- "$source_file" "$destination_file"
```

Avoid:

```bash
cp $source_file $destination_file
```

The quoted form preserves filenames containing spaces and many special characters.

### 4. Use Arrays for Command Arguments

When building commands dynamically, use arrays instead of storing an entire command in a string.

Example:

```bash
options=(-l -h)

ls "${options[@]}"
```

For a command with optional arguments:

```bash
args=()

if [[ "$show_hidden" == "yes" ]]; then
    args+=("-a")
fi

ls "${args[@]}"
```

This preserves argument boundaries and reduces quoting problems.

### 5. Avoid Unnecessary Use of eval

The `eval` command causes Bash to parse and execute generated text as shell code.

Example:

```bash
eval "$command"
```

Using `eval` with untrusted or insufficiently validated input can lead to command injection.

Prefer arrays, explicit command selection, and ordinary variable expansion.

### 6. Validate User Input

Do not assume that users always provide valid input.

Example:

```bash
read -r -p "Enter a number: " number

if [[ ! "$number" =~ ^[0-9]+$ ]]; then
    echo "Invalid number." >&2
    exit 1
fi
```

Validate:

- Required arguments.
- Numeric values.
- File paths.
- Directory paths.
- User permissions.
- Configuration values.

### 7. Use Functions to Organize Code

Divide large scripts into smaller functions.

Example:

```bash
show_header() {
    echo "======================"
    echo "  SYSTEM INFORMATION"
    echo "======================"
}

show_date() {
    date
}

show_hostname() {
    hostname
}

show_header
show_date
show_hostname
```

This improves readability and code reuse.

### 8. Handle Errors Explicitly

Check the results of important commands.

Example:

```bash
if cp report.txt backup/; then
    echo "Backup completed."
else
    echo "Backup failed." >&2
    exit 1
fi
```

Do not assume that every command succeeds.

### 9. Use Appropriate Exit Statuses

Use `0` for success and non-zero values for failures.

Example:

```bash
if [[ ! -f "$file" ]]; then
    echo "File not found." >&2
    exit 1
fi
```

This makes scripts easier to integrate with automation tools.

### 10. Avoid Hardcoded Paths When Possible

Use variables for reusable paths.

Example:

```bash
BACKUP_DIR="${BACKUP_DIR:-"$HOME/backups"}"
```

This allows users to override the destination without modifying the script.

Use absolute paths for commands when a controlled execution environment requires predictable command resolution.

### 11. Use Safe Temporary Files

Use `mktemp` instead of predictable temporary filenames.

Example:

```bash
temp_file=$(mktemp)

trap 'rm -f -- "$temp_file"' EXIT
```

This reduces filename collisions and helps protect temporary data.

### 12. Avoid Parsing ls Output

Do not use `ls` output as a reliable way to process filenames.

Avoid:

```bash
for file in $(ls *.txt); do
    echo "$file"
done
```

This breaks when filenames contain spaces, newlines, or other special characters.

For simple filename iteration:

```bash
for file in *.txt; do
    [[ -f "$file" ]] || continue
    printf '%s\n' "$file"
done
```

For more complex recursive processing:

```bash
while IFS= read -r -d '' file; do
    printf '%s\n' "$file"
done < <(find . -type f -name '*.txt' -print0)
```

### 13. Use Readable Formatting

Use indentation and blank lines to organize code.

Prefer:

```bash
if [[ -f "$file" ]]; then
    echo "File exists."
else
    echo "File does not exist."
fi
```

Avoid placing complex scripts into long, unreadable one-line commands.

### 14. Document Important Operations

Add comments to explain complex logic and potentially dangerous operations.

Example:

```bash
# Remove temporary backup files older than 30 days.
find "$BACKUP_DIR" -type f -mtime +30 -delete
```

Comments should explain why an operation is performed, especially when it may delete or modify data.

### 15. Follow the Principle of Least Privilege

Do not execute every script as root.

Run scripts with the minimum permissions required.

If a specific operation requires elevated privileges, use `sudo` only for that operation when appropriate.

This reduces the impact of mistakes and security vulnerabilities.

### 16. Be Careful with File Deletion

Commands such as `rm`, `find -delete`, and recursive cleanup operations can permanently remove data.

Validate paths before using destructive commands.

Example:

```bash
if [[ -n "$BACKUP_DIR" && -d "$BACKUP_DIR" ]]; then
    echo "Backup directory validated."
else
    echo "Invalid backup directory." >&2
    exit 1
fi
```

Never build destructive commands from untrusted or unchecked input.

### 17. Use ShellCheck and Syntax Validation

Before distributing or deploying scripts, run:

```bash
bash -n script.sh
```

Then:

```bash
shellcheck script.sh
```

Correct identified issues and test the script under the intended execution environment.

### 18. Test Scripts in a Safe Environment

Before using scripts on production systems:

- Test them in a virtual machine.
- Use temporary files and directories.
- Test both successful and failed operations.
- Verify file permissions.
- Test with filenames containing spaces.
- Test missing or invalid input.
- Check behavior when required commands are unavailable.
- Confirm cleanup and error handling.

### 19. Use Version Control

Store important scripts in a version control system such as Git.

Version control allows you to:

- Track changes.
- Review previous versions.
- Collaborate with others.
- Revert incorrect modifications.
- Document the development history.

### 20. Write Scripts for Reusability

A good script should work in more than one environment whenever possible.

Avoid assumptions about:

- Current working directory.
- Username.
- Home directory.
- Installed packages.
- Network interfaces.
- Filesystem layout.
- Distribution-specific commands.

Check dependencies and configuration values before executing important operations.

---

## Summary

Shell programming is an essential Linux skill that enables users to automate commands, manage system resources, and build reusable administrative tools.

Bash provides a wide range of features for writing scripts, including variables, arrays, environment configuration, quoting, expansion, input/output operations, operators, conditional statements, loops, and functions.

Command-line arguments allow users to control scripts dynamically, while exit statuses, signal handling, and error-handling techniques help make scripts more reliable.

Debugging tools such as `bash -n`, `bash -x`, and ShellCheck help identify problems and improve script quality.

Following scripting best practices, including proper quoting, input validation, safe temporary-file handling, and least-privilege execution, is essential when writing scripts that interact with Linux system resources.

| Command / Feature | Purpose |
|---|---|
| `bash --version` | Display Bash version information. |
| `command -v bash` | Locate the Bash executable. |
| `bash script.sh` | Execute a script using Bash. |
| `chmod +x script.sh` | Make a script executable. |
| `source script.sh` | Execute a script in the current shell. |
| `declare -p` | Display variable declarations and attributes. |
| `export` | Export variables to child processes. |
| `unset` | Remove variables or functions. |
| `read` | Read input from standard input. |
| `printf` | Display formatted output. |
| `test` | Evaluate conditions. |
| `[[ ]]` | Perform Bash conditional tests. |
| `$(( ))` | Perform arithmetic expansion. |
| `$(command)` | Perform command substitution. |
| `for` | Iterate over a list of values. |
| `while` | Repeat commands while a condition is true. |
| `until` | Repeat commands until a condition becomes true. |
| `break` | Terminate a loop. |
| `continue` | Skip the current loop iteration. |
| `local` | Declare function-local variables. |
| `return` | Return an exit status from a function. |
| `shift` | Shift positional parameters. |
| `getopts` | Parse short command-line options. |
| `exit` | Terminate a shell or script. |
| `trap` | Handle signals and shell events. |
| `set -e` | Enable automatic exit for many unhandled failures. |
| `set -u` | Treat unset variables as errors. |
| `set -o pipefail` | Propagate failures in pipelines. |
| `bash -n` | Check script syntax without execution. |
| `bash -x` | Execute a script with debugging output. |
| `shellcheck` | Analyze shell scripts for common problems. |
| `mktemp` | Create temporary files or directories. |

## Additional Resources

- [GNU Bash Manual](https://www.gnu.org/software/bash/manual/bash.html)
- [Bash Reference Manual](https://www.gnu.org/software/bash/manual/)
- [Bash Guide](https://mywiki.wooledge.org/BashGuide)
- [BashFAQ](https://mywiki.wooledge.org/BashFAQ)
- [ShellCheck Documentation](https://www.shellcheck.net/wiki/)
- [Google Shell Style Guide](https://google.github.io/styleguide/shellguide.html)
- [Advanced Bash-Scripting Guide](https://tldp.org/LDP/abs/html/)
- [Linux man-pages Project](https://www.kernel.org/doc/man-pages/)

---


## Practical Exercises

The following exercises are designed to reinforce the shell scripting concepts covered in this section. Complete them in a Linux environment using Bash. Create a dedicated working directory for your scripts and test your code with different inputs and conditions.

### Exercise 1 — Understanding Shell Scripting

1. Open a Linux terminal and identify your current shell:
   ```bash
   echo "$SHELL"
   ```
2. Check the available shell interpreters:
   ```bash
   cat /etc/shells
   ```
3. Display the installed Bash version:
   ```bash
   bash --version
   ```
4. Find the location of the Bash executable:
   ```bash
   command -v bash
   ```
5. Create a directory named `shell-practice`:
   ```bash
   mkdir -p shell-practice
   cd shell-practice
   ```
6. Create a file named `hello.sh` and add the following content:
   ```bash
   #!/usr/bin/env bash

   echo "Hello, Linux!"
   echo "Welcome to Shell Programming."
   ```
7. Identify the purpose of the shebang line.
8. Run the script using Bash:
   ```bash
   bash hello.sh
   ```

### Exercise 2 — Creating and Executing Shell Scripts

1. Create a script named `system-info.sh`.
2. Add a valid Bash shebang.
3. Display the following information:
   - Current username.
   - Current date and time.
   - Current working directory.
   - Hostname.
   - Bash version.
4. Make the script executable:
   ```bash
   chmod +x system-info.sh
   ```
5. Execute it directly:
   ```bash
   ./system-info.sh
   ```
6. Execute it using the Bash interpreter:
   ```bash
   bash system-info.sh
   ```
7. Compare both execution methods.
8. Remove the executable permission and try running the script directly.
9. Check the script for syntax errors:
   ```bash
   bash -n system-info.sh
   ```
10. Explain the difference between executing a script and sourcing it:
    ```bash
    source system-info.sh
    ```

### Exercise 3 — Understanding Shell Variables

1. Create a script named `variables.sh`.
2. Define variables for:
   - Your name.
   - Your age.
   - Your operating system.
   - Your favorite programming language.
3. Display their values using variable expansion.
4. Create a variable containing a directory path and use it to create that directory.
5. Use braces when combining variables with other text:
   ```bash
   name="RootBound"
   echo "Welcome to ${name}Project"
   ```
6. Create an integer variable and perform arithmetic operations:
   - Addition.
   - Subtraction.
   - Multiplication.
   - Division.
   - Modulo.
7. Display the length of a string using parameter expansion:
   ```bash
   echo "${#name}"
   ```
8. Experiment with default values:
   ```bash
   username="${USER_NAME:-Guest}"
   echo "$username"
   ```
9. Use `readonly` to create a variable that cannot be changed.
10. Use `unset` to remove a variable and verify that it no longer exists.
11. Create an indexed array and display its elements.
12. If using Bash 4 or later, create an associative array and access its values.

### Exercise 4 — Working with Environment Variables

1. Display the current environment variables:
   ```bash
   printenv
   ```
2. Display individual variables:
   ```bash
   echo "$HOME"
   echo "$PATH"
   echo "$USER"
   echo "$SHELL"
   echo "$PWD"
   ```
3. Create a shell variable:
   ```bash
   PROJECT="RootBound"
   ```
4. Try accessing it from a child Bash process:
   ```bash
   bash -c 'echo "$PROJECT"'
   ```
5. Export the variable:
   ```bash
   export PROJECT
   ```
6. Repeat the previous command and observe the difference.
7. Execute a command with a temporary environment variable:
   ```bash
   PROJECT="RootBound" bash -c 'echo "$PROJECT"'
   ```
8. Remove the exported variable:
   ```bash
   unset PROJECT
   ```
9. Create a custom environment variable in your Bash configuration file.
10. Reload the configuration:
    ```bash
    source ~/.bashrc
    ```
11. Verify that the variable is available in a new terminal session.
12. Explain why environment variables are inherited by child processes but changes made by child processes do not automatically affect their parent shell.

### Exercise 5 — Understanding Quoting and Expansion

1. Create a script named `quoting.sh`.
2. Define a variable containing a sentence with spaces:
   ```bash
   message="Linux shell scripting is powerful"
   ```
3. Display the variable using:
   - Double quotes.
   - Single quotes.
   - No quotes.
4. Observe how variable expansion behaves in each case.
5. Create a filename containing spaces:
   ```bash
   filename="my report.txt"
   ```
6. Create the file safely:
   ```bash
   touch "$filename"
   ```
7. Display the current date using command substitution:
   ```bash
   current_date=$(date)
   echo "$current_date"
   ```
8. Perform arithmetic expansion:
   ```bash
   result=$((10 + 5 * 2))
   echo "$result"
   ```
9. Experiment with brace expansion:
   ```bash
   echo file_{1..5}.txt
   ```
10. Experiment with pathname expansion:
    ```bash
    printf '%s\n' *.txt
    ```
11. Create a script that accepts multiple arguments and prints each argument safely using:
    ```bash
    printf '<%s>\n' "$@"
    ```
12. Explain why quoting variables is important when filenames or values contain spaces.

### Exercise 6 — Working with User Input and Output

1. Create a script named `user-input.sh`.
2. Ask the user to enter their name using `read`.
3. Display a personalized welcome message.
4. Ask the user to enter their age.
5. Validate that the entered age is a positive integer.
6. Ask the user to enter a password without displaying the input:
   ```bash
   read -r -s -p "Enter password: " password
   printf '\n'
   ```
7. Display the number of characters in the entered password without displaying the password itself.
8. Use `printf` to format a report containing the entered information.
9. Redirect standard output to `output.txt`.
10. Redirect standard error to `errors.txt`.
11. Use `2>&1` to combine standard error and standard output.
12. Use a here-document to display a multiline message.
13. Use `tee` to display output while saving it to a file.
14. Explain the difference between standard input, standard output, and standard error.

### Exercise 7 — Understanding Operators and Expressions

1. Create a script named `operators.sh`.
2. Define two integer variables.
3. Perform arithmetic operations:
   - Addition.
   - Subtraction.
   - Multiplication.
   - Division.
   - Modulo.
4. Compare the variables using numeric operators:
   - `-eq`
   - `-ne`
   - `-gt`
   - `-lt`
   - `-ge`
   - `-le`
5. Compare two strings using:
   - `=`
   - `!=`
   - `-z`
   - `-n`
6. Check whether a file exists using `-e`.
7. Check whether a path is a regular file using `-f`.
8. Check whether a directory exists using `-d`.
9. Check whether a file is readable, writable, and executable.
10. Use logical operators:
    - `&&`
    - `||`
    - `!`
11. Experiment with the `[[ ]]` conditional expression.
12. Use the `=~` operator to test a string against a regular expression.
13. Explain the difference between arithmetic expressions and string comparisons in Bash.

### Exercise 8 — Working with Conditional Statements

1. Create a script named `conditions.sh`.
2. Ask the user to enter a number.
3. Use `if`, `elif`, and `else` to determine whether the number is:
   - Positive.
   - Negative.
   - Zero.
4. Create a script that checks whether a file exists.
5. Extend it to check whether the file is readable and writable.
6. Ask the user to enter their age and classify the result into appropriate age groups.
7. Create a simple login simulation that checks a username and password.
   - Do not store real passwords in the script.
   - Use placeholder values only.
8. Use `case` to create a menu with the following options:
   - Display the current date.
   - Display the current directory.
   - Display the current username.
   - Exit the program.
9. Handle invalid menu selections.
10. Add input validation to prevent unexpected values from causing errors.

### Exercise 9 — Working with Loops

1. Create a script named `loops.sh`.
2. Use a `for` loop to display numbers from 1 to 10.
3. Use a `while` loop to display numbers from 10 down to 1.
4. Use an `until` loop to display numbers until a condition becomes true.
5. Create a loop that displays all elements of an array.
6. Use a C-style `for` loop:
   ```bash
   for ((i = 1; i <= 10; i++)); do
       echo "$i"
   done
   ```
7. Use `break` to stop a loop when a specific value is reached.
8. Use `continue` to skip selected iterations.
9. Create a script that reads a text file line by line:
   ```bash
   while IFS= read -r line || [[ -n "$line" ]]; do
       printf '%s\n' "$line"
   done < input.txt
   ```
10. Create a script that processes all `.txt` files in the current directory.
11. Use a loop to calculate the sum of numbers from 1 to 100.
12. Create a simple menu that continues running until the user selects Exit.
13. Explain why `for line in $(cat file.txt)` is not a reliable way to read files line by line.

### Exercise 10 — Working with Functions

1. Create a script named `functions.sh`.
2. Define a function named `greet` that displays a welcome message.
3. Define a function that accepts a username as an argument.
4. Create a function that adds two numbers.
5. Create a function that checks whether a file exists.
6. Use local variables inside a function:
   ```bash
   calculate() {
       local first="$1"
       local second="$2"
       echo $((first + second))
   }
   ```
7. Call each function with different arguments.
8. Create a function that returns a success or failure status.
9. Capture a function's standard output using command substitution.
10. Create a reusable function that checks whether a required command is installed.
11. Organize several functions into a separate file and load them using `source`.
12. Explain the difference between `return` and `echo` inside a function.

### Exercise 11 — Working with Command-Line Arguments

1. Create a script named `arguments.sh`.
2. Display the script name using `$0`.
3. Display the first three arguments using `$1`, `$2`, and `$3`.
4. Display the total number of arguments using `$#`.
5. Display all arguments using `"$@"`.
6. Compare `"$@"` with `"$*"`.
7. Use `shift` to process arguments one at a time.
8. Create a script that accepts a filename as its first argument.
9. Validate that the required argument was provided.
10. Add a `--help` option that displays usage information.
11. Use `getopts` to support short options such as:
    - `-f` for a filename.
    - `-v` for verbose output.
    - `-h` for help.
12. Handle invalid options and missing option arguments.
13. Create a script that accepts multiple filenames and checks whether each one exists.

### Exercise 12 — Understanding Exit Status and Error Handling

1. Create a script named `error-handling.sh`.
2. Execute a successful command and inspect its exit status:
   ```bash
   echo "Hello"
   echo "$?"
   ```
3. Execute a command that fails and inspect its exit status.
4. Use `exit 0` to indicate successful completion.
5. Use a nonzero exit status to indicate failure.
6. Create a script that checks whether a required command is installed.
7. Display error messages on standard error:
   ```bash
   echo "Error: Invalid input" >&2
   ```
8. Use `&&` and `||` to execute commands based on success or failure.
9. Experiment with:
   ```bash
   set -u
   set -o pipefail
   ```
10. Enable stricter error handling:
    ```bash
    set -Eeuo pipefail
    ```
11. Test how the script behaves when a command fails.
12. Use `trap` to execute a cleanup function when the script exits.
13. Create a temporary file using `mktemp` and ensure it is removed during cleanup.
14. Explain why checking command exit statuses is important in automation scripts.

### Exercise 13 — Debugging and Troubleshooting Shell Scripts

1. Create a script named `debugging.sh`.
2. Introduce a syntax error and check it using:
   ```bash
   bash -n debugging.sh
   ```
3. Execute the script with debugging enabled:
   ```bash
   bash -x debugging.sh
   ```
4. Enable debugging inside the script:
   ```bash
   set -x
   ```
5. Disable debugging:
   ```bash
   set +x
   ```
6. Use `printf` statements to inspect variable values.
7. Create a script with an undefined variable and test it with:
   ```bash
   set -u
   ```
8. Introduce an invalid command and inspect its exit status.
9. Install and run ShellCheck if it is available for your distribution:
   ```bash
   shellcheck debugging.sh
   ```
10. Fix all reported issues.
11. Use `type` and `command -v` to investigate command lookup problems.
12. Practice identifying common errors involving:
    - Missing quotes.
    - Incorrect variable names.
    - Invalid file paths.
    - Missing permissions.
    - Incorrect shebang lines.
    - Unexpected word splitting.
    - Incorrect exit statuses.

### Exercise 14 — Understanding Shell Script Best Practices

1. Review all scripts created in the previous exercises.
2. Ensure every Bash script has an appropriate shebang.
3. Quote variable expansions wherever necessary.
4. Use `"$@"` when forwarding command-line arguments.
5. Use `[[ ]]` for Bash-specific conditional expressions.
6. Use `printf` for predictable formatted output.
7. Validate user input and command-line arguments.
8. Check whether required commands are available before using them.
9. Use meaningful variable and function names.
10. Divide complex scripts into reusable functions.
11. Use `local` for function-specific variables.
12. Handle errors and return meaningful exit statuses.
13. Use `trap` to clean up temporary files.
14. Avoid unnecessary use of `sudo`.
15. Avoid using `eval` with untrusted input.
16. Use ShellCheck to identify potential issues.
17. Add comments to explain non-obvious operations.
18. Test scripts with valid, invalid, empty, and unexpected inputs.
19. Verify that scripts do not modify important system files unintentionally.
20. Document the purpose, requirements, and usage of each script.

### Exercise 15 — Final Challenge: Linux System Administration Toolkit

Create a Bash script named `rootbound-toolkit.sh` that provides an interactive menu for performing basic Linux system administration tasks.

**Requirements:**

1. Display a welcome message and the current username.
2. Display a menu with the following options:
   - System Information
   - Disk Usage
   - Memory Usage
   - Running Processes
   - Network Information
   - File and Directory Checker
   - Exit
3. Use a loop to keep the menu running until the user selects Exit.
4. Use `case` to process menu selections.
5. Implement each menu operation as a separate function.
6. Use command-line arguments to support:
   - `--help`: Display usage information.
   - `--version`: Display the script version.
   - `--non-interactive`: Run a basic system report without showing the menu.
7. Validate all user input.
8. Check whether required commands are available before executing them.
9. Redirect error messages to standard error.
10. Use meaningful exit statuses.
11. Include a cleanup function and register it with `trap`.
12. Ensure that the script does not require root privileges for its normal operations.
13. Make the script executable and test every menu option.

**Suggested system commands:**

```bash
uname
hostname
uptime
df
free
ps
ip
```

**Expected output:**

The script should provide organized system information and allow users to navigate between menu options without restarting the program.

### Exercise 16 — Shell Programming Knowledge Check

Answer the following questions to evaluate your understanding of Bash scripting:

1. What is a shell script?
2. What is the purpose of a shebang line?
3. What is the difference between Bash and a terminal?
4. What is the difference between executing and sourcing a script?
5. How do you make a shell script executable?
6. What is the difference between a shell variable and an environment variable?
7. What does the `export` command do?
8. What is the difference between single quotes and double quotes?
9. What is command substitution?
10. What is the purpose of `read`?
11. What are standard input, standard output, and standard error?
12. What is the difference between `[ ]` and `[[ ]]`?
13. What is the purpose of `if`, `elif`, and `else`?
14. What is the difference between `for`, `while`, and `until` loops?
15. What do `break` and `continue` do?
16. How do you define and call a Bash function?
17. What is the difference between `return` and `exit`?
18. What do `$0`, `$1`, `$#`, and `"$@"` represent?
19. What does an exit status of `0` indicate?
20. What is the purpose of `set -e`, `set -u`, and `set -o pipefail`?
21. What is the purpose of `trap`?
22. How can you debug a Bash script?
23. What is ShellCheck?
24. Why should variables generally be quoted?
25. Why should scripts validate user input and handle errors?

---

**Goal:** Develop practical shell scripting skills by creating, executing, and debugging Bash scripts, managing variables and environment settings, working with user input and command-line arguments, implementing conditional statements, loops, and functions, and building reliable scripts with proper error handling and automation techniques.

<p align="right">
  <a href="../Day-12/README.md">← Day 12</a>
  &nbsp; | &nbsp;
  <a href="../Day-14/README.md">Day 14 →</a>
  &nbsp; | &nbsp;
  <a href="#day-13--shell-programming">Back to top ↑</a>
</p>
