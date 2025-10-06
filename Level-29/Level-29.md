## Level 29 → Level 30 

-----

### Understanding the Task

The goal was to clone the Git repository at `ssh://bandit29-git@localhost:2220/home/bandit29-git/repo` and find the password for `bandit30`. I needed to search beyond the main branch for hidden credentials, as the primary `README.md` was censored.

-----

### 1\. Cloning the Repository and Initial Inspection

I created and entered a temporary directory using `mktemp -d` and cloned the repository using the password for `bandit29`, making sure to specify the non-standard port **2220**:

```bash
mktemp -d
cd <temporary_directory>
git clone ssh://bandit29-git@localhost:2220/home/bandit29-git/repo
cd repo
```

An initial check of **`README.md`** confirmed the password was masked, displaying the message `<no passwords in production!>`.

-----

### 2\. Discovering Hidden Branches

Since the `master` branch was censored, I first used `git branch` and `git status` to get a sense of the repository's status and current branch:

```bash
git branch
* master
```

```bash
git status
On branch master
Your branch is up to date with 'origin/master'.
# ...
```

The output confirmed I was on the **`master`** branch and that it was synchronized with the remote, but it gave no indication of other remote branches. To view **all** branches, including those existing only on the remote server, I used **`git branch -a`**:

```bash
git branch -a
```

This revealed a key branch named **`remotes/origin/dev`**, which suggested a development environment where passwords might be left unmasked.

-----

### 3\. Checking the Development Branch

I used **`git checkout`** to switch to the remote `dev` branch, which Git automatically sets up locally:

```bash
git checkout dev
```

The switch revealed new contents in the directory, confirmed by listing the files:

```bash
ls
# Output included: code  README.md
```

Finally, I checked the contents of the **`README.md`** file on this `dev` branch:

```bash
cat README.md
```

This version of the file, intended for development purposes, contained the password for the next level:

```markdown
## credentials

- username: bandit30
- password: <ACTUAL PASSWORD>
```

From this, I was able to determine the password for the next level.

---

[⬅️ Previous](../Level-28/Level-28.md) | [Next ➡️](../Level-30/Level-30.md)

