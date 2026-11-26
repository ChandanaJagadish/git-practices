# Day 10 – Git Revert, Reset, and Cherry-Pick

Today, we are going to learn three important Git commands:

1. Git Revert
2. Git Reset
3. Git Cherry-Pick

## 1. Git Revert

**Git Revert is used to undo the changes introduced by a particular commit.**

Imagine you have made a commit, but later you realize that you don't want those changes.

Instead of deleting the previous commit from history, Git creates a new commit that reverses the changes introduced by that earlier commit.

### Practical example

**Step 1: Create a file and add some content.**

```bash
git init
touch file1.txt
```

Add some content to `file1.txt`.

**Step 2: Stage and commit the file.**

```bash
git add file1.txt
git commit -m "Add file1"
```

**Step 3: Check the commit history.**

```bash
git log --oneline
```

You can see your commit ID (also called the commit hash).

**Step 4: Revert the commit.**

```bash
git revert COMMIT_ID
```

Replace `COMMIT_ID` with the actual commit hash.

Git creates a new commit that reverses the changes introduced by the selected commit.

**Important:** Revert does not delete the original commit. It preserves the history and adds another commit to undo the changes.

---

## 2. Git Reset

**Git Reset is used to move the current branch pointer (HEAD) back to an earlier commit.**

Unlike revert, reset moves the branch history backwards. Depending on the reset type, it also determines what happens to your changes in the staging area and working directory.

There are three types of Git Reset:

### A. Git Reset --soft

```bash
git reset --soft COMMIT_ID
```

- Moves the branch pointer back to the specified commit.
- Keeps the changes from the commits being undone in the staging area.
- Your changes remain staged and ready to commit again.

### B. Git Reset --mixed

```bash
git reset --mixed COMMIT_ID
```

- Moves the branch pointer back.
- Keeps the changes in your working directory.
- Removes those changes from the staging area.
- You need to stage them again using `git add`.

**Note:** `--mixed` is the default reset option. So, `git reset COMMIT_ID` behaves the same way as `git reset --mixed COMMIT_ID`.

### C. Git Reset --hard

```bash
git reset --hard COMMIT_ID
```

- Moves the branch pointer back.
- Removes the changes from the staging area.
- Discards tracked working-directory changes introduced after the target commit.

**Warning:** Hard reset can permanently discard uncommitted work. Use it carefully.

### Difference Between Soft, Mixed, and Hard Reset

| Reset type | Staging area | Working directory |
|---|---|---|
| `--soft` | Changes remain staged | Changes remain |
| `--mixed` | Changes become unstaged | Changes remain |
| `--hard` | Changes are discarded | Tracked changes are discarded |

### Practical example

**Step 1: Create a file and commit it.**

```bash
git init
touch file1.txt
git add file1.txt
git commit -m "Initial commit"
```

**Step 2: Modify the file and create another commit.**

Add some content to `file1.txt`.

```bash
git add file1.txt
git commit -m "Update file1"
```

**Step 3: Check the commit history.**

```bash
git log --oneline
```

Copy the commit ID of the earlier commit.

**Step 4: Try soft reset.**

```bash
git reset --soft COMMIT_ID
```

Now check:

```bash
git status
```

You will see that the changes from the later commit are still staged.

You can now commit them again if needed.

**Step 5: Try mixed reset.**

```bash
git reset --mixed COMMIT_ID
```

Check the status:

```bash
git status
```

The changes will remain in your working directory but will no longer be staged.

**Step 6: Try hard reset.**

```bash
git reset --hard COMMIT_ID
```

Now the tracked changes introduced after the selected commit are discarded.

You can explore all three reset types to understand how they behave.

---

## 3. Git Cherry-Pick

**Git Cherry-Pick is used to copy a particular commit from one branch and apply it to another branch.**

Imagine you have two branches:

- `main`
- `feature-login`

You are working on the login feature in `feature-login`. You have made multiple commits, but you want only one particular commit from that branch in `main`.

Instead of merging the entire branch, you can use Git Cherry-Pick.

### Practical example

**Step 1: Create a new branch.**

```bash
git switch -c feature-login
```

**Step 2: Create a file and commit it.**

```bash
touch login.txt
git add login.txt
git commit -m "Add login page"
```

**Step 3: Make another commit in the feature branch.**

Create another file or modify an existing one.

```bash
git add .
git commit -m "Add login validation"
```

**Step 4: Switch back to main.**

```bash
git switch main
```

**Step 5: Make another commit in main.**

```bash
touch home.txt
git add home.txt
git commit -m "Add home page"
```

**Step 6: Go to the feature branch and check its commit history.**

```bash
git switch feature-login
git log --oneline
```

Copy the commit ID of the particular commit you want to bring into `main`.

**Step 7: Switch back to main.**

```bash
git switch main
```

**Step 8: Cherry-pick the selected commit.**

```bash
git cherry-pick COMMIT_ID
```

Git applies the changes introduced by that commit to your current branch (`main`) and creates a new commit.

Now, the selected feature commit's changes are available in `main` without merging the entire `feature-login` branch.

---

## 4. Quick Revision

| Command | Purpose |
|---|---|
| `git revert COMMIT_ID` | Creates a new commit that reverses an earlier commit |
| `git reset --soft COMMIT_ID` | Moves the branch pointer back and keeps changes staged |
| `git reset --mixed COMMIT_ID` | Moves the branch pointer back and keeps changes unstaged |
| `git reset --hard COMMIT_ID` | Moves the branch pointer back and discards later tracked changes |
| `git cherry-pick COMMIT_ID` | Applies a particular commit to the current branch |

### Remember the difference

- **Revert:** Undo a commit by creating another commit.
- **Reset:** Move the branch pointer backwards.
- **Cherry-pick:** Take one particular commit from another branch and apply it to the current branch.

---

**That's it for Day 10 – Git Revert, Reset, and Cherry-Pick!**