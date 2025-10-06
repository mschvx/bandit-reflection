## Level 27 → Level 28

-----

### Understanding the Task

The goal was to clone a **Git repository** hosted at `ssh://bandit27-git@localhost/home/bandit27-git/repo` on the non-standard **port 2220**. The password for the Git user is the same as the password for `bandit27`. The objective was to inspect the repository's contents to find the next password.

-----

### 1\. Creating a Temporary Working Directory

Since the home directory for `bandit27` is restricted, I first created a temporary directory to perform the Git operations and ensure I had write permissions:

```bash
mkdir /tmp/bandit27_work
cd /tmp/bandit27_work
```

*Note: In the wargame, using a temporary location like `/tmp` or one created with `mktemp -d` is crucial when the default home directory is restricted.*

-----

### 2\. Cloning the Git Repository

My initial attempt to clone the repository without specifying the port failed because SSH defaults to port 22, while the server was listening on port **2220**.

**Failed attempt:**

```bash
git clone ssh://bandit27-git@localhost/home/bandit27-git/repo
```

To correctly specify the non-standard port in the Git URL, the port number must be placed between the hostname and the path, separated by a colon (`:`).

**Successful command:**

```bash
git clone ssh://bandit27-git@localhost:2220/home/bandit27-git/repo
```

I entered the password for **`bandit27`** when prompted, and the repository was successfully cloned into a new folder named `repo`.

-----

### 3\. Accessing the Password

I navigated into the newly cloned repository directory:

```bash
cd repo
```

Then, I listed the contents of the repository to find the file containing the password:

```bash
ls -l
```

I found a file named **`README`**. I displayed its contents using `cat`:

```bash
cat README
```

The content of the `README` file contained the password for the next level.

From this, I was able to determine the password for the next level.

---

[⬅️ Previous](../Level-26/Level-26.md) | [Next ➡️](../Level-28/Level-28.md)


