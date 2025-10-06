## Level 30 → Level 31

-----

### Understanding the Task

The objective was to clone the Git repository at `ssh://bandit30-git@localhost:2220/home/bandit30-git/repo` and find the password for `bandit31`. Based on past levels, I knew the password would not be immediately obvious, but it would be hidden within a feature of the Git repository.

-----

### 1\. Cloning the Repository and Initial Inspection

I first created a temporary directory and navigated into it:

```bash
mktemp -d
cd <temporary_directory>
```

My initial attempt to clone with the incorrect `sh://` protocol failed. I quickly corrected this to the proper **`ssh://`** protocol, remembering to include the non-standard port **2220**, and authenticated with the `bandit30` password:

```bash
git clone ssh://bandit30-git@localhost:2220/home/bandit30-git/repo
cd repo
```

An inspection of **`README.md`** showed no password:

```bash
cat README.md
# Output: just an epmty file... muahaha
```

I checked the branches, but only the `master` branch was present, ruling out the previous level's trick:

```bash
git branch -a
# Output: * master / remotes/origin/HEAD -> origin/master / remotes/origin/master
```

-----

### 2\. Discovering the Password via Tags

Since the password was not in the current file, the commit history, or other branches, I checked the repository for **Git tags**, which are typically used to mark specific points in the history (like release versions).

I used the **`git tag`** command to list all tags:

```bash
git tag
# Output: secret
```

A tag named **`secret`** was found, which strongly suggested it held the password.

Finally, I used the **`git show`** command with the tag name to display the contents associated with that tag:

```bash
git show secret
```

This command displayed the content of the tag, which was the password for the next level:

```bash
<ACTUAL PASSWORD>
```

From this, I was able to determine the password for the next level.

---

[⬅️ Previous](../Level-29/Level-29.md) | [Next ➡️](../Level-31/Level-31.md)

