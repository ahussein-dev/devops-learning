# 👥 Users, Groups and Permissions

## 🔑 Key Concepts

### 🔒 File Permissions

rwx - read, write, execute

There are three sets of permissions, always in this order:

- Owner - the user the file belongs to
- Group - the users in the group assigned to the file
- Others (public) - every other user on the system

On a directory, `r` lets you list what's inside, `w` lets you create, delete and rename things inside, and `x` lets you enter it.

### 🔢 Binary, Octal and String Representation

|Example|rwx|rw-|r-x||
|---|---|---|---|---|
|Binary|111|110|101|111 110 101|
|Octal|7 (4+2+1)|6 (4+2+0)|5 (4+0+1)|765|

## 💻 Commands

### 👤 Users

- `sudo useradd newuser` - add new user
- `sudo passwd newuser` - add password to new user
- `su - newuser` - login as newuser

### 👥 Groups

- `groups` - check which groups the user is in
- `sudo usermod -aG sudo newuser` - add new user to sudo group
- `sudo deluser newuser sudo` - remove user from the sudo group
- `sudo groupadd devops` - add new group
- `sudo gpasswd -d newuser devops` - remove user from the devops group
- `sudo groupdel devops` - remove the whole group

### 🔧 Changing File Permissions

- `ls -l` - show permissions, owner and group
- `chmod 777 file.txt` - give everyone all permissions using octal notation (best avoided)
- `chmod 700 file.txt` - give only the owner all permissions
- `chmod u+x,g+x,o-r file.txt` - give/remove permissions
- `chmod -R g-w my_directory` - apply the change to the directory and everything in it

### 🏷️ Changing Ownership

- `sudo chown asma:devops file.txt` - change the owner and group

## 🧪 Examples

### 👀 Reading Permissions

```
drwxrwxr-x  4 asma asma   4096 Dec 21 15:56  CoderCo
```

- `d` - it's a directory
- `rwx` - the owner (`asma`) can read, write and execute
- `rwx` - users in the group (`asma`) can read, write and execute
- `r-x` - everyone else can read and execute, but not write

### 📜 File Permissions in a Script

```bash
#!/bin/bash
# change the permissions of example.txt to be executable by the user
chmod u+x example.txt
echo "Permissions changed for example"
```

## 💡 What I Learned

I learnt about the three types of file permissions (read, write and execute) and how to change them for the owner, group and others. I also learnt how to add new users and groups, and how to change a file's owner and group.

- Group means all the users in the group assigned to the file, and others means every other user on the system
- Permissions can be written as letters or numbers, e.g. `rwxr-xr-x` is the same as `755`, because r = 4, w = 2 and x = 1
- On a directory, `x` means being able to enter it, not run it
- `-R` applies a change to a directory and everything inside it, so I need to be careful with it
- `chmod 777` gives everyone full access, so it's best avoided