# Basic Linux Commands – Q1 (CO1)

Run these commands one at a time in the **Ubuntu terminal**. Press Enter after each command.

## 1. `pwd`

**Purpose:** Displays the present working directory.

```bash
pwd
```

**Example output:**

```text
/home/pallavi
```

## 2. `whoami`

**Purpose:** Displays the username of the currently logged-in Linux user.

```bash
whoami
```

**Example output:**

```text
pallavi
```

## 3. `date`

**Purpose:** Displays the current system date and time.

```bash
date
```

**Example output:** The terminal displays the current date, time, time zone, and year. The exact result changes whenever the command is run.

## 4. `ls`

**Purpose:** Lists files and directories in the current directory.

```bash
ls
```

**Example output:** The names of files and folders in the current directory. It may be empty if no files have been created.

## 5. `ls -la`

**Purpose:** Lists all files, including hidden files, with detailed information such as permissions, owner, size, and modification date.

```bash
ls -la
```

**Example output format:**

```text
drwxr-xr-x  2 pallavi pallavi 4096 Dec  4 19:00 .
drwxr-xr-x  3 root    root    4096 Dec  4 18:50 ..
-rw-r--r--  1 pallavi pallavi  220 Dec  4 18:50 .bash_logout
```

The names, dates, sizes, and permissions shown on your computer may be different.

## 6. `cd ~`

**Purpose:** Changes the current directory to the home directory of the logged-in user.

```bash
cd ~
```

## Suggested Command Sequence

```bash
cd ~
pwd
whoami
date
ls
ls -la
```

## Practical Observation

- `pwd` shows the current directory.
- `whoami` shows the logged-in user.
- `date` displays the system date and time.
- `ls` lists visible files and directories.
- `ls -la` includes hidden files and detailed file information.
- `cd ~` takes the user to their home directory.

> **Evidence note:** The outputs above are examples, not a claim that every command has already been executed on this computer. For submission evidence, run the commands in Ubuntu and add screenshots of your own terminal output.
