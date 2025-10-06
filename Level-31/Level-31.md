## Level 31 → Level 32

-----

### Understanding the Task

Unlike previous levels where the password was retrieved from the remote Git repository, the goal for this level was to **push a new file** with specific content to the remote repository's **`master`** branch. The remote repository had a special script (a pre-receive hook) that would automatically provide the next password upon a successful, correct push.

**Requirements:**

1.  **File Name:** `key.txt`
2.  **File Content:** `May I come in?`
3.  **Branch:** `master`

-----

### 1\. Cloning the Repository and Reading Instructions

I started by navigating to the temporary directory and cloning the repository using the `bandit31` password:

```bash
cd /tmp/<temp_dir>
git clone ssh://bandit31-git@localhost:2220/home/bandit31-git/repo
cd repo
```

The instructions were found in the **`README.md`** file, confirming the task:

```bash
cat README.md
# ... Details: File name: key.txt, Content: 'May I come in?', Branch: master
```

-----

### 2\. Creating the Required File

I created the file `key.txt` with the exact required content using `vim`:

```bash
vim key.txt
# Inserted: May I come in?
cat key.txt
# Verified the content
```

### 3\. Troubleshooting the Git Add

The standard `git add` command failed, providing a hint about a hidden `.gitignore` file:

```bash
git add key.txt
# Output: The following paths are ignored by one of your .gitignore files: key.txt
```

I used `ls -a` to find the hidden file and then viewed its contents:

```bash
ls -a
# Output included: .gitignore
cat .gitignore
# Output: *.txt  (This ignores all files ending in .txt, including key.txt)
```

To resolve this, I removed the `.gitignore` file, as it was blocking the addition of `key.txt`:

```bash
rm .gitignore
```

### 4\. Committing and Pushing the Changes

With the blocker removed, I performed the final Git steps:

1.  **Stage** the new file for commit:
    ```bash
    git add key.txt
    ```
2.  **Commit** the change locally:
    ```bash
    git commit -m "Adding key.txt for next level"
    ```
3.  **Push** the local commit to the remote repository:
    ```bash
    git push
    ```

Upon pushing, the remote server's pre-receive hook processed the commit. Because the file name (`key.txt`) and content (`May I come in?`) were correct, the server script executed, revealing the password for the next level in the output:

```
remote: Well done! Here is the password for the next level:
remote: <password>
```

From the remote output, I was able to determine the password for the next level.

---

[⬅️ Previous](../Level-30/Level-30.md) | [Next ➡️](../Level-32/Level-32.md)

