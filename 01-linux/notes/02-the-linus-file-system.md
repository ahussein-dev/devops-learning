# The Linux File System

## What Is a File System?

A file system is the way an operating system organises, stores and finds files on a storage device such as a hard drive or SSD. Without one, a drive would just be a mass of data with no way to tell where one file ends and the next begins.

* Linux arranges everything in a single tree of directories, starting at `/`, known as the root directory
* Every file has a path that describes where it is in the tree, e.g. `/home/asma/notes.txt`
* Extra drives and USB sticks don't get their own letter like `C:` or `D:` in Windows. They are attached (mounted) to a directory inside the same tree
* Most things are represented as files, including hardware devices

## 🔑 Key Concepts

### 🌳 Linux File System Directories

#### 🏠 User and temporary files

* `/home` - each user's personal folder, e.g. `/home/asma`
* `/root` - home directory of the root (admin) user
* `/tmp` - temporary files, usually cleared on reboot
* `/media` - where removable drives such as USB sticks appear
* `/mnt` - for mounting drives manually and temporarily

#### ⚙️ Configuration and data

* `/etc` - system-wide configuration files
* `/var` - data that changes often, such as logs
* `/run` - information about running programs since the last boot
* `/srv` - data served by the system, such as website files

#### 📦 Programs

* `/bin` - essential commands, such as `ls` and `cp`
* `/sbin` - system admin commands
* `/lib` - shared libraries that programs need to run
* `/usr` - most installed programs, along with their libraries and documentation
* `/opt` - optional third-party software

#### 🖥️ System and hardware

* `/boot` - files needed to start the system, including the kernel
* `/dev` - hardware devices represented as files
* `/proc` - live information about running processes and the kernel
* `/sys` - live information about hardware and drivers

## 💻 Commands

### 📄 Files

* `touch` - make file
* `cp multiline.txt multiline2.txt` - copy a file
* `mv multiline2.txt multiline_delete.txt` - rename a file
* `mv multiline_delete.txt my_directory` - move a file into a directory
* `rm` - remove file

### 📁 Directories

* `mkdir "My Project"` or `mkdir My\ Project` - make directory
* `mkdir -p project/src/components` - nested directories
* `mkdir .hidden` - make a hidden directory
* `cp -r my_directory my_directory2` - copy a directory and everything in it
* `rmdir` - remove empty directory
* `rm -r my_directory` - removes files and directory

### 👀 Viewing and Combining Files

* `cat file.txt file2.txt > file3.txt` - combine two files
* `cat file.txt >> file2.txt` - append one file to another
* `head -n 3 file.txt` - show the first 3 lines
* `tail -n 3 file.txt` - show the last 3 lines
* `head -n 3 multiline.txt | tail -n 1` - show only line 3, by passing the first 3 lines to `tail`

## 📝 Vim Text Editor

* `vim file.txt` - open a file in Vim, creating it when you save if it doesn't exist

### 🎛️ Modes

* Command Mode - move around, delete text or copy lines
* Insert Mode - insert/edit text
* Visual Mode - select text

### 🔄 Switching modes

* `a` or `i` - move into Insert Mode from Command Mode
* `v` - move into Visual Mode
* `Esc` - go back to Command Mode

### ⌨️ Command Mode

#### 🧭 Moving around

* `0` - move to the beginning of the line
* `shift + 4` aka `$` - move to the end of the line
* `w` - shift between words
* `b` - move backwards by a word
* `e` - move to the end of a word
* `:3` - move to line number e.g. 3
* `/myword` - search and use `n` to move to the next occurrence and `shift + n` for the previous occurrence

#### ✂️ Editing

* `dd` - remove an entire line
* `D` - remove from the cursor to the end of the line
* `yy` - copy line
* `p` - paste copied line
* `u` - undo
* `ctrl + r` - redo

#### 🔢 Line numbers

* `:set number` and `:set nonumber` - to get line number on/off

#### 💾 Saving and quitting

* `:w` - save current file and stay in session
* `:wa` - save all modified and stay in session
* `:wq` - save the current file and quit
* `:qa!` - quit without saving

## 🧪 Examples

### 🎯 Getting One Line From a File

```bash
echo "Line 1" > multiline.txt
echo "Line 2" >> multiline.txt
echo "Line 3" >> multiline.txt
head -n 2 multiline.txt | tail -n 1
```

Output:

```
Line 2
```

## 💡 What I Learned
* Linux keeps everything in one directory tree starting at `/`, and each main directory has its own purpose, e.g. `/etc` for configuration and `/var` for logs
* `/` and `/root` are different: `/` is the top of the tree, while `/root` is the admin user's home folder
* `>` overwrites a file, while `>>` adds to the end of it, so mixing them up can wipe a file's contents
* `mv` both moves and renames files, depending on whether the destination is an existing directory
* `rm` doesn't send files to a recycle bin, so I need to double-check before using it, especially `rm -r`
* The pipe `|` passes the output of one command into another, which lets me combine simple commands like `head` and `tail` to get exactly the line I want
* Vim has different modes for different jobs, and pressing `Esc` takes me back to Command Mode if I get stuck