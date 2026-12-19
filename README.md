# Git & GitHub — Level 2: Create a Python Repo and Raise a Pull Request

## Learning goal

Create a new GitHub repository for a tiny Python project, make a simple function, push it, then replace that function with a package-based implementation on a new feature branch and raise a Pull Request.

**Do not merge the Pull Requests.**

## Project idea

Build a tiny greeting app:

- File: `main.py`
- First version: write a simple function yourself.
- Second version: use a third-party package to replace your own implementation.

For this exercise, use **`pyfiglet`** to render text as ASCII art.

Repository name suggestion: `python-greeting-lab`

---

## Task 1 — Create a new GitHub repository

1. Sign in to GitHub.
2. Create a new **public** repository named `python-greeting-lab`.
3. Add a short description, such as `Beginner Python and Git branching practice`.
4. Initialize it with a `README.md`.
5. Copy the repository URL.
6. Clone the repository to your computer.
7. Move into the project folder.

### Check your understanding

- What is the repository URL?
- Which folder was created by `git clone`?
- Which remote is configured?

> **Branch safety tip:** Before doing any work, run `git status` and `git branch --show-current`. Write down the current branch name. Never assume you are on the branch you intended.

---

## Task 2 — Inspect the repository and plan the branches

1. Find the name of the default branch (usually `main`).
2. Why do teams use separate branches for development and production?
3. Create a branch named `dev`.
4. Create a branch named `prod`.
5. List the local branches.
6. Switch back to `main`.
7. Confirm the current branch.

### Suggested branch naming convention

- `main` — stable default branch
- `dev` — integration/development branch
- `prod` — production-oriented branch
- `feature/<short-description>` — one focused change

For this learning exercise, do not make application changes directly on `main` or `prod`.

> **Branch safety tip:** Before every edit, stage, commit, push, pull, or PR, run `git branch --show-current`. Also run `git status` to check for uncommitted changes. If the branch name is not the one you expect, stop and switch to the correct branch.

---

## Task 3 — Create the first Python function

1. Switch to `dev`.
2. Create a file named `main.py`.
3. Write a function called `make_greeting(name)` that returns a greeting string.
4. Call the function with your own name and print the result.
5. Run the program with Python.
6. What output do you get?
7. Run `git status`.
8. Inspect the changes before staging them.

Example target behavior (write the code yourself):

```text
Input name: Viki
Output: Hello, Viki!
```

### Check your understanding

- What is the working directory?
- What does Git mean when it says a file is untracked?
- How can you view the exact change before committing?

> **Branch safety tip:** Confirm you are on `dev` immediately before you start editing and again before you commit.

---

## Task 4 — Stage, commit, and push the first version

1. Stage `main.py`.
2. Check the staged changes.
3. Commit with the message `Add simple greeting function`.
4. Inspect the commit history.
5. Push `dev` to GitHub.
6. Open GitHub and confirm the `dev` branch contains `main.py`.
7. Check that the commit appears on GitHub.

### Check your understanding

- What is the difference between `git add` and `git commit`?
- What is the difference between `git commit` and `git push`?
- Does pushing a branch automatically create a Pull Request?

> **Branch safety tip:** Before committing, verify the branch name and staged diff. Before pushing, verify the branch name and remote URL with `git remote -v`.

---

## Task 5 — Create a Pull Request for the first version

1. On GitHub, open a Pull Request from `dev` into `main`.
2. Give it the title `Add simple Python greeting`.
3. Add a short description of the change.
4. Review the **Files changed** tab.
5. Review the **Commits** tab.
6. Do not merge the PR.

### Check your understanding

- Which branch is the base branch?
- Which branch is the compare/head branch?
- What does a reviewer see in the PR?
- Why is a PR useful even for a tiny change?

> **Branch safety tip:** Before creating the PR, confirm the source is `dev` and the destination is `main`. Do not merge it.

---

## Task 6 — Prepare a new feature branch for the package version

Now implement the same behavior using a third-party package.

1. Return to your terminal.
2. Switch to `dev`.
3. Pull the latest changes for `dev`, if needed.
4. Create a new branch named `feature/pyfiglet-greeting`.
5. Confirm the new branch is active.
6. Check the working tree is clean before editing.

### Check your understanding

- Why should this change use a new feature branch?
- What is the difference between `dev` and `feature/pyfiglet-greeting`?

> **Branch safety tip:** Run `git branch --show-current` after creating the branch. Do not install or edit anything until it prints `feature/pyfiglet-greeting`.

---

## Task 7 — Install and use `pyfiglet`

1. Check which Python version is installed.
2. Create and activate a virtual environment.
3. **Before installing the package, create a `.gitignore` file.**
4. Add `.venv/` to `.gitignore` so your local virtual environment is not committed.
5. Install the `pyfiglet` package into that environment.
6. Run a short test to verify the package works.
7. Update `main.py` so `make_greeting(name)` uses `pyfiglet` to render the greeting as ASCII art.
8. Keep the function name `make_greeting(name)`.
9. Run the program and inspect the output.
10. Create a `requirements.txt` file that records the dependency.
11. Check `git status` and inspect the diff. Confirm `.venv/` is ignored and is not listed as a file to commit.

### Check your understanding

- What is `pip` used for?
- Why is a virtual environment useful?
- Why should a project record its dependencies?
- What does `requirements.txt` tell another developer to install?
- Is `pyfiglet` part of Python's standard library?

> **Branch safety tip:** Before editing or installing project dependencies, confirm that `feature/pyfiglet-greeting` is the current branch. Before staging, check `git status` and review the diff.
>
> **`.gitignore` tip:** Ignore local-only files and folders such as `.venv/`, `__pycache__/`, and `*.py[cod]`. Do not ignore `requirements.txt`—it should be committed so others can install the project's dependencies.

---

## Task 8 — Commit and push the package version

1. Stage the updated `main.py`.
2. Stage `requirements.txt`.
3. Review all staged changes.
4. Commit with the message `Use pyfiglet for greeting output`.
5. Inspect the latest commit.
6. Push `feature/pyfiglet-greeting` to GitHub.
7. Open GitHub and confirm both files are present on the feature branch.

### Check your understanding

- Which files changed?
- Why should `requirements.txt` be committed?
- What happens if you forget to push your commit?

> **Branch safety tip:** Before committing, verify the feature branch and staged diff. Before pushing, confirm you are pushing `feature/pyfiglet-greeting`, not `dev`, `prod`, or `main`.

---

## Task 9 — Raise a second Pull Request

1. Open your GitHub repository.
2. Create a Pull Request from `feature/pyfiglet-greeting` into `dev`.
3. Use the title `Replace greeting implementation with pyfiglet`.
4. Explain that the change uses a package and adds a dependency file.
5. Review the changed files and commits.
6. Do not merge the PR.

### Check your understanding

- Why should this PR target `dev` rather than `prod`?
- Which files should appear in the PR?
- How can a reviewer tell what changed?
- What should you do if the PR shows the wrong base or compare branch?

> **Branch safety tip:** Check the PR direction carefully: base = `dev`; compare/head = `feature/pyfiglet-greeting`. Stop if either is wrong. Do not merge.

---

## Task 10 — Final review

Answer these in your own words:

1. What is the difference between `main`, `dev`, `prod`, and a feature branch?
2. What is the difference between a working directory, staging area, and local repository?
3. What is the difference between commit and push?
4. What does pull do?
5. What does a Pull Request do?
6. Why is the second change on a new branch?
7. Why should `requirements.txt` be included?
8. What can go wrong if you commit on the wrong branch?
9. How do you confirm which remote repository you are using?
10. Why should you review the diff before committing?

---

## Command reference

Use these commands as needed. Try to explain what each one does before running it.

```bash
git status
git branch
git branch --show-current
git switch main
git switch dev
git switch -c feature/pyfiglet-greeting
git remote -v
git pull
git add main.py requirements.txt
git diff
git diff --staged
git commit -m "Your commit message"
git push -u origin dev
git push -u origin feature/pyfiglet-greeting
git log --oneline
python --version
python -m venv .venv
python -m pip install pyfiglet
python -m pip freeze
```

Activation commands differ by operating system:

**macOS / Linux**

```bash
source .venv/bin/activate
```

**Windows PowerShell**

```powershell
.venv\Scripts\Activate.ps1
```

## Important notes

- Use the same GitHub repository throughout the exercise.
- Keep the Pull Requests open for review; **do not merge them**.
- Do not commit the virtual environment folder (`.venv/`). Add it to `.gitignore`, along with Python cache files such as `__pycache__/` and `*.py[cod]`.
- Do commit `.gitignore` and `requirements.txt`. The former keeps local-only files out of Git; the latter records the package dependency. `pip freeze` can show installed packages; review its output before saving it as a project's dependency list.
- A team may use different branch policies. Here, `main`, `dev`, and `prod` are practice conventions, not universal requirements.
