## Level 28 → Level 29

-----

### Understanding the Task

The objective was to clone a Git repository hosted at `ssh://bandit28-git@localhost:2220/home/bandit28-git/repo` and find the password for `bandit29`. Although the current version of the file in the repository masked the password, the history of the repository (past commits) might contain the unmasked credential.

-----

### 1\. Cloning the Repository and Initial Inspection

First, I created a temporary working directory and navigated into it, as the home directory likely has writing restrictions:

```bash
mktemp -d
cd <temporary_directory>
```

Next, I used the `git clone` command, specifying the non-standard port **2220** in the URL. I used the password for `bandit28` to authenticate.

```bash
git clone ssh://bandit28-git@localhost:2220/home/bandit28-git/repo
```

After cloning into the `repo` directory, I examined the only file, `README.md`:

```bash
cd repo
cat README.md
```

The file confirmed the password was hidden:

```markdown
# Bandit Notes
Some notes for level29 of bandit.

## credentials

- username: bandit29
- password: xxxxxxxxxx
```

-----

### 2\. Investigating Git History

Since the current version of the file was censored, I needed to check the file's history using `git log` to see if a previous commit contained the password before it was hidden.

```bash
git log
```

This revealed the commit history:

```
commit 710c14a2e43cfd97041924403e00efb00b3a956e (HEAD -> master, origin/master, origin/HEAD)
Author: Morla Porla <morla@overthewire.org>
Date:   Fri Aug 15 13:16:10 2025 +0000

    fix info leak

commit 68314e012fbaa192abfc9b78ac369c82b75fab8f
Author: Morla Porla <morla@overthewire.org>
Date:   Fri Aug 15 13:16:10 2025 +0000

    add missing data

commit a158f9a82c29a16dcea474458a5ccf692a385cd4
Author: Ben Dover <noone@overthewire.org>
Date:   Fri Aug 15 13:16:10 2025 +0000

    initial commit of README.md
```

The commit message **`fix info leak`** (the most recent commit) suggested this was where the password was hidden. I decided to examine the two previous commits.

-----

### 3\. Recovering the Password

I used `git checkout` with the commit hashes, moving backwards in history, and checking the `README.md` file after each switch.

**A. Checking the Initial Commit:**

```bash
git checkout a158f9a82c29a16dcea474458a5ccf692a385cd4
cat README.md
```

This version showed the password as `<TBD>`, so it was not the correct one.

**B. Checking the Middle Commit:**

```bash
git checkout 68314e012fbaa192abfc9b78ac369c82b75fab8f
cat README.md
```

This commit, titled **`add missing data`**, successfully revealed the actual password for `bandit29`:

```markdown
# Bandit Notes
Some notes for level29 of bandit.

## credentials

- username: bandit29
- password: <ACTUAL PASSWORD>
```

From this, I was able to determine the password for the next level.

---

[⬅️ Previous](../Level-27/Level-27.md) | [Next ➡️](../Level-29/Level-29.md)


