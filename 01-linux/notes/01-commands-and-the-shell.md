# 💻 Commands and the Shell

## 📚 Key Concepts

### 🐧 What is Linux?

Linux is just a kernel (the core engine of the OS). The kernel's job is to talk to the hardware, such as the CPU, memory and disk, so that programs can use it. People bundle it with tools and apps to make a complete OS, called a distribution (distro), such as Ubuntu or Debian.

Distros differ in their package manager. The package manager is the program that installs software, e.g. `apt` on Ubuntu and Debian, `dnf` on Fedora and Red Hat.

### 📦 Different Linux Distros

|Distro|Known for|Often used for|Package manager|
|---|---|---|---|
|Ubuntu|Beginner-friendly, based on Debian|Desktops, servers and cloud VMs|`apt`|
|Debian|Very stable, run by a community|Servers that need to be reliable|`apt`|
|Red Hat (RHEL)|Paid support from a company|Large businesses, such as banks|`dnf`|
|Alpine|Very small and lightweight|Docker containers|`apk`|

Servers use LTS (Long Term Support) releases for years of fixes, e.g. Ubuntu 24.04 LTS.

### 🌍 Linux on Different OS

Windows and macOS have their own kernels, so to use Linux you need to run it somewhere:

- Killercoda - a web playground, nothing to install (restarts every session, so your work isn't saved)
- AWS - a virtual machine in the cloud, works from any OS (can cost money if left running)
- VirtualBox - a virtual machine on your own laptop, often used on Windows
- WSL (Windows Subsystem for Linux) - runs Linux inside Windows
- UTM - a virtual machine on a Mac

#### Virtual Machines

A virtual machine (VM) is a whole computer made of software, running in a window. It has its own OS and kernel. Your laptop is the host, and the VM is the guest.

#### Choosing the Right ISO

An ISO is a single file containing everything needed to install an OS. It must match your laptop's chip (CPU), because an OS is binary code compiled for one type of CPU.

|Chip type|Found in|Also called|
|---|---|---|
|`arm64`|Apple Silicon Macs (M1 and later)|`aarch64`|
|`amd64`|Intel Macs and most Windows PCs|`x86-64`, `x64`|

- `uname -m` - check your chip type on Linux or Mac

### 💬 What are Commands?

- Textual instructions that tell the OS what to do
- Various options and arguments that can modify their behaviour

**Command Anatomy:** **command-options-arguments**

- Command - the program or action to run, e.g. `cd`, `ls`, `mkdir`
- Options - change how the command behaves, e.g. `-l`, `-a`, `-R` (also called flags)
- Arguments - what the command acts on, such as a file or folder, e.g. `file.txt`, `CoderCo`

**Example:** `ls -l CoderCo`

- `ls` - the command: list files and folders
- `-l` - the option: use the long format
- `CoderCo` - the argument: the folder to list

**💡 Good to know**

- Commands, options and file names are case-sensitive: `-r` and `-R` can mean different things
- Short options can usually be combined: `ls -l -a` is the same as `ls -la`
- Many options have a long version with two dashes: `ls -a` is the same as `ls --all`
- Some options need their own value: in `head -n 3 file.txt`, the `3` belongs to `-n`
- Spaces separate each part, so names with spaces need quotes: `mkdir "My Project"`

#### Commands Manual Page

Each command has its manual page showing the options and arguments the command has.

### 🐚 Shell

In the terminal, the command is interpreted by the shell. The shell is like a translator that takes our command and makes the computer do what we want. The most common shell is Bash (Bourne Again Shell). Different shells have different purposes.

#### Bash Shell

- Configuration file: `.bashrc`
- Location: user's home directory (`~/`)
- Usage: job control, command-line editing, shell aliases and functions, unlimited size command history, integer arithmetic in a base from 2-64, customizations such as setting aliases, environment variables, defining functions

#### Zsh Shell

- Configuration file: `.zshrc`
- Location: user's home directory (`~/`)
- Usage: customizing the Zsh interactive shell, including defining aliases, setting environment variables, and configuring the prompt

#### How Shells Work

When you type your command into the terminal, the shell checks that your command actually lives on your hard drive, usually in `/bin`. Most commands are pre-compiled programs already stored on your laptop as raw code. The shell asks the Linux kernel (the core engine of the OS) to load that binary program into RAM (the short-term working memory), so your CPU can execute it directly.

**Example**

1. You type in the `ls` command
2. The shell understands you are trying to run the `ls` program
3. The shell looks for the program in certain directories that are listed in the `PATH` environment variable
4. The shell then runs the program; the shell asks the Linux kernel to load the binary program into RAM and the CPU executes it
5. The resulting list of files and folders in the current directory is displayed in the terminal

## 🛠️ Commands

### Help

- `man command` - manual page for chosen command

### Navigation

- `pwd` - print working directory
- `ls` - list files and folders in current directory
- `ls -a` - list all including hidden
- `ls -R` - list all subdirectories and their contents too
- `cd` - change directory
- `cd ..` - move up a level

### echo, cat and grep

- `echo "Hello World"` - echoes what's in the string
- `echo "Hello World" > file.txt` - creates file if it doesn't exist and writes the string as text
- `echo "Hello World 2" >> file.txt` - adds the string to the end of the file
- `cat file.txt` - show the contents of a file (short for concatenate)
- `grep "Hello" file.txt` - searches for lines containing "Hello"

### Shell

- `echo $SHELL` - show your default shell
- `echo $PATH` - show the directories searched for commands
- `which zsh` - show where the `zsh` program is
- `whoami` - show the current username
- `sudo chsh -s $(which zsh) $(whoami)` - change your default shell to ZSH

## 🧠 What I Learned

I learnt what a command actually is and refreshed my knowledge on navigation commands such as pwd, ls and cd. I learnt how to use the echo command to view and write text and the cat command to show contents of a file, concatenate files with new text, combine multiple files into a new file and concatenate one file into another. I learnt that the grep command stands for global regular expression print and allows you to search for word/lines in a file.