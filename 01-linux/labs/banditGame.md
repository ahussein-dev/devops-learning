# 🎮 Bandit Game

[Bandit](https://overthewire.org/wargames/bandit/) is a game by OverTheWire for practising Linux commands. Each level hides the password for the next one.

**How each level works**

1. Log in to the level with SSH
2. Find the password for the next level
3. Save it on my own machine
4. `exit`, then log in as the next user

## 🔑 Key Concepts

### 🌐 SSH

SSH (Secure Shell) lets you log in to another computer and use its terminal over a network.

`ssh bandit0@bandit.labs.overthewire.org -p 2220`

- `bandit0` - the user to log in as
- `bandit.labs.overthewire.org` - the computer to connect to (the host)
- `-p 2220` - the port to use, as SSH normally uses port 22

**💡 Good to know**

- The first time you connect, type `yes` in full to trust the computer (`y` isn't accepted)
- Nothing shows when you type or paste a password, but it is working
- `Could not resolve hostname` - the address is wrong
- `Connection timed out` - nothing answered, e.g. the network is blocking the port
- `Permission denied` - you reached the computer, but the login was wrong

### 📖 Human-Readable Files

- A human-readable file contains normal text. A binary file contains data meant for programs, and looks like gibberish
- It's about what's inside the file, not its name

### ➖ File Names Starting With a Dash

- `-` on its own means "read from stdin" (the keyboard), so `cat -` waits for you to type
- Names starting with `-` are treated as options
- Adding `./` makes it a path instead, e.g. `cat ./-notes.txt` reads the file called `-notes.txt` in the current folder

## 💻 Commands

### 🚪 Connecting

- `ssh user@host -p 2220` - log in to another computer using port 2220
- `ssh -o ConnectTimeout=15 user@host` - give up after 15 seconds instead of hanging
- `exit` - log out

### 🏷️ File Types and Sizes

- `file notes.txt` - show what type of file it is, e.g. `ASCII text` or `data`
- `file ./*` - check every file in the current folder (`*` matches anything, except hidden files)
- `ls -l` - the size in bytes is the number just before the date
- `du -b notes.txt` - show the size of a file in bytes
- `reset` - fix the terminal if a binary file has messed it up

### 🔍 find

Searches a folder and everything inside it, including hidden files.

- `find .` - start in the current folder
- `find /` - search the whole system
- `-name "notes.txt"` - search by name
- `-type f` - files only
- `-type d` - directories only
- `-size 50c` - exactly 50 bytes (`c` means bytes)
- `-executable` - files and folders you can execute
- `! -executable` - `!` means not
- `-user asma` - owned by the user `asma`
- `-group devops` - belongs to the group `devops`

**💡 Good to know**

- A file has to match all of the options to be shown
- If `find` prints nothing, it found no matches, so check where it's searching
- The dash goes on the option, not its value: `-group devops`, not `-group -devops`
- Copy the path exactly as `find` shows it, e.g. in `./folder/.file`, the second dot is part of the file's name

## 🧪 Examples

### 🎯 Combining find Options

Find a file in the current folder that is exactly 50 bytes and not executable:

```bash
find . -type f -size 50c ! -executable
```

### 🖥️ Searching the Whole System

Find a 50 byte file owned by the user `asma` and the group `devops`, anywhere on the system:

```bash
find / -type f -size 50c -user asma -group devops 2> /dev/null
```

`2> /dev/null` hides the `Permission denied` errors from folders I can't look in.

## 💡 What I Learned

- I can log in to another computer with SSH, and the port matters
- Some characters have a special meaning to commands, so I use `./` to show that I mean a file name
- `file` tells me what's inside a file without opening it
- `find` can search lots of folders at once, which is much quicker than checking each one myself
- Where I start the search matters: `.` only looks in the current folder, while `/` looks everywhere