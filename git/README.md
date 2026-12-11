# Typical & Highly Useful Git Commands

## Essentials

```bash
git clone git@github.com:<user_name>/the-repo-you-are-cloning.git
```
1. Clones your remote origin repo locally.

```bash
git fetch upstream
```
2. Pulls in the remote changes not present in your local repo. Downloads objects and references from another repository.

```bash
git merge upstream/master
```
3. Merges any changes fetched into your working files.

```bash
git add <file>
```
4. Start tracking new files and also stage changes to already tracked files.

```bash
git status
git diff
```
5. Tells us what files and assets have been modified and staged.

```bash
git status -s
```
Displays what files have been removed, changed or modified.

- `M` – modified
- `A` – added
- `AM` – file has not been altered since it was last added

```bash
git commit -m 'the message goes here for the commit'
```
Records a snapshot of the project into your history at the time of your commit.

```bash
git add '*.<file_extension>'
```
Adds all file types with the same extension, especially from different directories. Without quotes the command will only execute within the same directory it's been called from.

```bash
git rm --cached <file>
```
Unstages a file from the working tree (i.e. stops tracking the file).

```bash
git log
```
Remembers all the changes we've committed so far, in the order we committed them.

```bash
git log --summary
```
See where new files were added for the first time or where files were deleted.

```bash
git remote add origin git@github.com:<user_name>/<repo_name>.git
```
Creates a brand new remote repository.

```bash
git remote -v
```
Show a list of the current remote repositories.

```bash
git reset <file>
```
Removes the desired file from the staging area.

```bash
git branch -r
```
List all the remote branches currently tracked.

```bash
git remote prune origin
```
Deletes branch locally if it has been removed remotely. Helps to remove stale references.

```bash
git checkout -- <target>
```
Changes the desired target back to the state of the last commit. A target can be a file or a directory (for example).

```bash
git rebase
```
Rebase allows you to easily change a series of commits, reordering, editing, or squashing commits together into a single commit.

> **Be warned:** it's considered bad practice to rebase commits which you have already pushed to a remote repo. Doing so may invoke the wrath of the git gods. See [interactive rebase](https://help.github.com/articles/interactive-rebase).

## Adding

```bash
git add <list of files>
```
For example: `git add readme.md license.txt` (can be multiples).

```bash
git add --all
```
Add all the new files since last commit.

```bash
git add *.txt
```
Add all `.txt` files in the directory.

## Staging

```bash
git diff
```
Show unstaged differences since last commit.

```bash
git diff --staged
```
Gets the staged differences and displays what has changed since our last commit.

## Reverting

```bash
git reset HEAD <file>
```
`HEAD` is the last commit on the current branch we are on. What if you stage something you didn't need to be staged? This is the key.

```bash
git checkout -- <file>
```
Reset all changes to a file since last commit.

```bash
git reset --soft HEAD^
```
What if you regret a commit? This will undo your last commit. (`^` means move to the commit before `HEAD`, and puts changes into staging.)

```bash
git reset --hard HEAD^
```
Traverse through commits and revert back one by one.

```bash
git reset --hard HEAD
```
Undo last commit and all changes.

```bash
git commit --amend -m "added another file to the commit"
```
New commit message will override previous commit message.

## Remotes

> "Remotes are kinda like bookmarks"

```bash
git remote -v
```
Show the current remote repos.

```bash
git remote add <name> <address>
```
Add a new remote repo.

```bash
git remote rm <name>
```
Remove remote repo.

## Cloning, Branching, Fetching & Merging

```bash
git fetch
```
Pulls down any changes but doesn't merge them.

```bash
git branch <branch name>
```
Makes a new branch.

```bash
git checkout <branch name>
```
Switches branch and puts you on a different timeline.

```bash
git merge <branch>
```
Merges branch into master.

```bash
git branch -d <branch name>
```
Deletes branch.

```bash
git checkout -b <branch name>
```
Creates a new branch and then switches to it.

**Vi editor quick exit:** `:wq` + Enter

```bash
git fetch origin
git checkout -t <remote>/<branch>
```
Fetches a remote branch not available locally. Also reference issue #7.

## Pushing & Pulling

```bash
git push -u origin master
```
(`origin` = remote repo name, `master` = local branch name.) Lets you just run `git push` later on without specifying name and branch.

```bash
git pull
```
Pull changes in and sync up your repo. Doesn't update local code.

## Branching

```bash
git branch -r
```
List all remote branches.

```bash
git remote show origin
```
Show all the remote branches.

```bash
git push origin :<branch name>
```
Deletes the remote branch.

```bash
git branch -D <branch name>
```
Delete the local repo branch, and if you don't want the commits any longer on it then delete them too.

```bash
git remote prune origin
```
Deletes the branch locally if it has been removed remotely. Helps to remove stale references.

## Rebasing

> "Merge commits are bad"

```bash
git rebase
```
Move all changes to master local which are not in `origin/master` remote to a temporary area.

## History

```bash
git log
```
Viewing the commit history.

```bash
git config --global color.ui true
```
Color codes the commit SHA.

```bash
git log --pretty=oneline
```
or

```bash
git log --graph --oneline --all
```
Commit and history is one line.

```bash
git log --pretty=format:"%h ..."
```
Exactly how you want the output, using placeholders (use `git help log`).

```bash
git log --until <value>
```
Date ranges. For example, you could grab everything from the year 2013 using `git log --until 2013`.

## Removal

```bash
git rm <filename>
```
Removes file completely.

```bash
git rm --cached <file names>
```
Won't be deleted from your file system, but keeps the local changes still.

## Help

```bash
git help
git help <command>
```


# Generating a New SSH Key and Adding It to the ssh-agent

This GitHub guide walks you through creating an SSH key for authenticating with GitHub and loading it into the ssh-agent so you don't have to retype your passphrase constantly.

## Background

SSH (Secure Shell) lets you read and write to GitHub repositories by proving your identity with a **private key** stored on your machine. The matching **public key** is what you upload to GitHub. You can protect the private key with a **passphrase**, which you'd normally enter on every use. The **ssh-agent** is a background program that holds your keys and remembers the passphrase for you. If you're unsure whether you already have a key, check for existing ones first.

## Step 1: Generate the key

1. Open Terminal (macOS/Linux) or Git Bash (Windows).
2. Run:

   ```shell
   ssh-keygen -t ecdsa -b 384 -C "your_email@example.com"
   ```

   The email is just a label. If your system doesn't support ECDSA with the P-384 curve, use the fallback:

   ```shell
   ssh-keygen -t rsa -b 4096 -C "your_email@example.com"
   ```

3. Press **Enter** to accept the default save location. If you already have a key there, use a custom filename so you don't overwrite it.
4. Enter a secure passphrase when prompted, and confirm it.

> **Security note:** Since March 15, 2022, GitHub no longer supports DSA keys (`ssh-dss`). RSA keys created after November 2, 2021 must use a SHA-2 signature algorithm, and some older clients may need upgrading.

## Step 2: Add the key to the ssh-agent

The steps differ by operating system.

### macOS

1. Start the agent:

   ```shell
   eval "$(ssh-agent -s)"
   ```

2. On macOS Sierra 10.12.2 or later, edit (or create) `~/.ssh/config`:

   ```text
   Host github.com
     AddKeysToAgent yes
     UseKeychain yes
     IdentityFile ~/.ssh/id_ecdsa
   ```

   - Omit `UseKeychain` if you have no passphrase.
   - If you get a `Bad configuration option: usekeychain` error, add `IgnoreUnknown UseKeychain` to the `Host` section.

3. Add the key and store the passphrase in your keychain:

   ```shell
   ssh-add --apple-use-keychain ~/.ssh/id_ecdsa
   ```

   - Before macOS Monterey (12.0), the flag was `-K`.
   - Use Apple's built-in `ssh-add`, not versions from Homebrew or MacPorts.
   - If you're still prompted for your passphrase, add the command to `~/.zshrc` (or `~/.bashrc`).

### Windows

1. In an **admin** PowerShell, make sure the ssh-agent service is running:

   ```powershell
   Get-Service -Name ssh-agent | Set-Service -StartupType Manual
   Start-Service ssh-agent
   ```

2. In a **non-admin** terminal, add your key:

   ```powershell
   ssh-add c:/Users/YOU/.ssh/id_ecdsa
   ```

3. **Troubleshooting:** If Git still asks for your passphrase, Git for Windows is probably using its bundled `ssh.exe` instead of the Windows OpenSSH client. Fix it with:

   ```powershell
   git config --global core.sshCommand "C:/Windows/System32/OpenSSH/ssh.exe"
   git config --global gpg.ssh.program "C:/Windows/System32/OpenSSH/ssh-keygen.exe"
   ```

   Alternatively, reinstall Git for Windows and choose **Use external OpenSSH**.

> GitHub Desktop is an alternative that avoids SSH keys entirely.

### Linux

1. Start the agent:

   ```shell
   eval "$(ssh-agent -s)"
   ```

2. Add your key:

   ```shell
   ssh-add ~/.ssh/id_ecdsa
   ```

### Notes for all platforms

- If you named your key something other than `id_ecdsa`, substitute your own filename.
- If the agent won't start, you may need `sudo -s -H`, `exec ssh-agent bash`, or `exec ssh-agent zsh`.

## Step 3: Add the public key to GitHub

On every operating system, the last step is to upload your **public key** (the `.pub` file) to your GitHub account so GitHub can recognize you.

## Hardware security keys

To authenticate with a physical security key, plug it in and generate a different type of key:

```shell
ssh-keygen -t ed25519-sk -C "your_email@example.com"
```

- If you get an `invalid format` or `feature not supported` error, your device doesn't support Ed25519. Use `-t ecdsa-sk` instead.
- Touch the button on the device when prompted.
- Accept the default file location and optionally set a passphrase.
- Add the public key to GitHub as above.
- On macOS and Linux you may need to update your SSH client first.

## Key takeaways

- Generate a key pair, protect it with a passphrase, and load it into the ssh-agent for convenience.
- Never share the private key. Only the public key goes to GitHub.
- Platform differences mostly affect how the agent is started and how passphrases are stored (macOS keychain, Windows service, plain Linux agent).
- Use modern algorithms such as ECDSA, Ed25519, or RSA 4096 with SHA-2. Avoid DSA.