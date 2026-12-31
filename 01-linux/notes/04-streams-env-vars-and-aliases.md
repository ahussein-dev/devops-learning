# Streams, Environment Variables and Aliases

## 🔑 Key Concepts

### 🌱 Environment Variables

- `PATH` - directories where the system looks for executables
- `HOME` - the current user's home directory
- `USER` - the current user's username
- `SHELL` - the current user's default shell

## 💻 Commands

### 🔀 Standard Input and Output

- `<` - use a file as the input of a command
- `>` - write the output to a file, replacing what's in it
- `>>` - add the output to the end of a file
- `ls nonexistent 2> error.txt` - redirect the error to a file
- `ls nonexistent Templates &> all_outputs.txt` - redirect all outputs to a file
- `ls nonexistent 2> /dev/null` - discard errors
- `ls nonexistent Templates &> /dev/null` - discard all outputs and errors

### 🔧 Setting Environment Variables

- `env` or `printenv` - print current environment variables

**Temporarily**

- `export JAVA_HOME=/usr/lib/jvm/default-java` - set a variable until the terminal is closed
- `echo $JAVA_HOME` - check it

**Permanently**

- `vim ~/.zshrc` - open the .zshrc file in vim
- `export MY_VAR="Hello World"` - add this to the file
- `source ~/.zshrc` - apply the changes
- `echo $MY_VAR` - check it

The shell only reads `.zshrc` when it starts. `source` makes your current shell read it again. Opening a new terminal would work too.

**Editing PATH**

- `export PATH=$PATH:/home/asma` - add `/home/asma` to the end of `PATH` (temporary unless added to `~/.zshrc`)
- `echo $PATH` - you should see the new path in there

### 📜 Scripts

- `vim greet.sh` - create the script
- `chmod +x greet.sh` - add execute permission
- `./greet.sh` - execute the script

### ⚡ Aliases

**Temporary**

- `alias hello='echo "Hello World"'` - create a shortcut until the terminal is closed

**Permanent**

- `vim ~/.zshrc` - open the .zshrc file in vim
- `alias hello='echo "Hello World"'` - add this to the file
- `source ~/.zshrc` - apply changes
- `hello` - use alias

## 🧪 Examples

### 🚀 Writing and Running a Script

Contents of `greet.sh`:

```bash
#!/bin/bash
echo "Hello, $USER"
```

Make it executable and run it:

```bash
chmod +x greet.sh
./greet.sh
```

## 💡 What I Learned

I learnt how to redirect the output and errors of a command, how to set environment variables, and how to create aliases as shortcuts for longer commands. I also learnt how to write a simple script and run it.

- Normal output and errors are separate streams, so `>` only redirects the output, `2>` only redirects the errors and `&>` redirects both
- Sending something to `/dev/null` throws it away
- Environment variables and aliases set in the terminal are temporary, so I need to add them to `~/.zshrc` to keep them
- The shell only reads `~/.zshrc` when it starts, so I use `source` to apply changes straight away
- When editing `PATH`, I need to include `$PATH` so I add to the list of folders instead of replacing it
- A script needs execute permission (`chmod +x`) before I can run it with `./`