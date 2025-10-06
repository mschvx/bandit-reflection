## Level 32 → Level 33

-----

### Understanding the Task

The objective was to escape a restricted shell environment, labeled the **"UPPERCASE SHELL"**, which appeared to be converting all user input to uppercase before execution, thereby breaking standard, lowercase-only Linux commands. Once escaped, the password for `bandit33` was to be found in the usual location.

-----

### 1\. Analyzing and Escaping the Restricted Shell

Upon logging in, the shell displayed a `>>` prompt. I confirmed the restricted behavior by attempting standard commands:

```bash
>> ls
sh: 1: LS: Permission denied
>> cd
sh: 1: CD: Permission denied
```

The error messages showed the shell was attempting to execute the uppercase versions of the commands (**LS**, **CD**), which either failed due to the nonexistent command or due to permission issues imposed by the restricted environment.

The key to escaping this specific shell involves the `$0` variable. In a Unix-like shell, the special parameter **`$0`** holds the **name of the shell or script being executed**. By executing `$0` itself, I was effectively telling the current restricted shell to restart or execute a new instance of itself, but this often drops the user into the **underlying, unrestricted shell** (like `/bin/bash` or `/bin/sh`) before the restrictive wrapper is reapplied.

Executing `$0` successfully broke out of the restricted wrapper:

```bash
>> $0
```

The prompt changed from `>>` to the standard `$`, indicating a successful escape to a normal shell environment.

### 2\. Retrieving the Password

Once in the normal shell, I could execute standard commands in lowercase to find the next password:

```bash
$ whoami
# Output: bandit33
$ cat /etc/bandit_pass/bandit33
# Output: <ACTUAL PASSWORD>
```

From this, I was able to determine the password for the next level.

---

[⬅️ Previous](../Level-31/Level-31.md)

