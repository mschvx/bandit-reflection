## Level 26 → Level 27

-----

### Understanding the Task

The goal is to obtain the password for **Level 27**. Upon logging in as `bandit26` (after the previous level's shell break), I needed to examine the current directory for clues.

-----

### Investigating the Directory and File Permissions

I used `ls -l` to see the files and their permissions in the directory:

```bash
ls -l
```

The output revealed a peculiar file named `bandit27-do`:

```
-rwsr-x--- 1 bandit27 bandit26 14884 Aug 15 13:16 bandit27-do
```

The key observation here is the **'s' bit** in the permissions for the **user** field (`r**s**r-x---`). This 's' (or **SetUID bit**) means that when the executable is run by the user `bandit26` (who is in the group `bandit26`), the process will execute with the **effective user ID** of the file's owner, which is **`bandit27`**. This is a common mechanism in the Bandit wargame to elevate privileges.

-----

### Executing the SetUID Program

To confirm the SetUID functionality, I executed `bandit27-do` with the `id` command:

```bash
./bandit27-do id
```

The output confirmed that my **effective user ID (euid)** was indeed **`bandit27`**:

```
uid=11026(bandit26) gid=11026(bandit26) euid=11027(bandit27) groups=11026(bandit26)
```

Since the program runs as `bandit27`, I can now use it to execute commands that only the `bandit27` user has permission to run, specifically accessing the password file for Level 27.

-----

### Accessing the Password

I used the `bandit27-do` executable to run the `cat` command and read the password file:

```bash
./bandit27-do cat /etc/bandit_pass/bandit27
```

This executed `cat /etc/bandit_pass/bandit27` with the permissions of the `bandit27` user, successfully revealing the password for the next level.

From this, I was able to determine the password for the next level.

---

[⬅️ Previous](../Level-25/Level-25.md) | [Next ➡️](../Level-27/Level-27.md)


