# Version Control with Git and GitHub

Version control is the backbone of modern software and research workflows.
It helps you track changes, collaborate, and avoid the problem of having many versions of the same file.
With Git and GitHub, you can work reproducibly, roll back mistakes, and share your work with others.

---

## Why version control matters in R&D

- **Reproducibility**: Track exactly what changed and when.
- **Collaboration**: Share code, data, and notes with supervisors or teammates.
- **Backup**: Keep your work safe in a remote repository.
- **Transparency**: Make your process visible and auditable.

```{note}
You can use Git for any text-based artefact: code, notebooks, Markdown notes, small configuration files, and small datasets.

Git cannot look into binary files (Powerpoint, Word, image files etc.) and see the changes in the files. Most of the proprietry files used by modern software have their own versioning system. However, by creating habit of documentation along with metadata, you can keep track of changes in your data.

For large files, consider Git LFS or data repositories.
```

---

## Key concepts

- **Repository (repo)**: A project folder tracked by Git.
- **Commit**: A snapshot of your project at a point in time with a message.
- **Branch**: A parallel line of development, the default is often `main`.
- **Remote**: The version of your repo hosted online, for example on GitHub.
- **Clone**: Download a copy of a remote repo to your machine.
- **Push**: Upload local commits to the remote.
- **Pull**: Fetch and merge changes from the remote to your local repo.
- **.gitignore**: A file listing paths Git should not track, for example temporary files or large datasets.

---

## Working with Git

For version control there are many different software that can be used, most famous are git and mercurial. Git is the most used version control. Git can handle the local versioning of your files. Whereas you can use Github or Gitlab to store and share files online.

Let's start with handling files in the local computer (your laptop):

Working with Git for version control requires at least some basic experience working with the command line. Modern IDEs come with integrated git solution which can help use git in a graphical way. In this part I will show VSCode IDE.

First step is installing git in your system.
You can download and install git from this link. [Git](https://git-scm.com)

You need to set your identity for git to know who makes changes in the files for that repository(folder).

Set your global identity once on your machine:

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```

Override per repository when needed:

```bash
git config user.name "Your Name (Work)"
git config user.email "you@work.edu"
```

Check current settings:

```bash
git config --list
```

---

## Create a repository and make your first commit

```bash
# Create a new folder and initialise Git
mkdir my-project && cd my-project
git init

# Add a README
echo "# My Project" > README.md

# Tell Git to track the file and commit it
git add README.md
git commit -m "Add initial README"
```

Add a `.gitignore` to keep the repo clean:

```bash
# Create a basic .gitignore
printf "__pycache__/\n.ipynb_checkpoints/\n.DS_Store\n*.env\n*.log\n" > .gitignore
git add .gitignore
git commit -m "Add .gitignore for common temporary files"
```

---

## Connect to GitHub with SSH

```bash
# Add the remote, replace with your repo
git remote add origin git@github.com:your-username/rd-playbook.git

# Push the current branch and set upstream
git push -u origin main
```

Test your SSH connection if needed:

```bash
ssh -T git@github.com
```

Expected output: a greeting that confirms authentication.

```{tip}
If your remote uses HTTPS and you prefer SSH, switch it with:
`git remote set-url origin git@github.com:your-username/your-repo.git`
```

---

## Typical daily workflow

1. **Pull** the latest work: `git pull`
2. **Edit** files and test locally
3. **Review changes**: `git status`, `git diff`
4. **Stage** changes: `git add <files-or-dirs>`
5. **Commit** with a clear message: `git commit -m "Short imperative summary"`
6. **Push** to GitHub: `git push`

```{note}
Write informative commit messages. A useful pattern is:
- Short title in imperative mood, about 50–72 characters
- Optional longer body explaining the why and any consequences
```

---

## Branching for experiments, even when working solo

Create a feature branch for a risky change or experiment:

```bash
git checkout -b feat-better-plots
# work, add, commit
git push -u origin feat-better-plots
```

Open a pull request on GitHub and review your own changes before merging. This gives you a clean history and an opportunity to write a short rationale.

Merge locally if you prefer:

```bash
git checkout main
git pull
git merge --no-ff feat-better-plots
git push
```

Delete the branch when finished:

```bash
git branch -d feat-better-plots
git push origin --delete feat-better-plots
```

---

## Common commands: quick reference

```bash
# Status and history
git status
git log --oneline --graph --decorate
git show <commit>

# See changes
git diff                     # unstaged changes
git diff --staged            # staged changes

# Stage and commit
git add <path>               # stage file or folder
git add -A                   # stage all changes
git commit -m "Message"

# Branching
git branch                   # list branches
git checkout -b <name>       # create and switch
git switch -c <name>         # alternative create and switch
git switch <name>            # switch to existing

# Remote operations
git remote -v
git pull
git push
git push -u origin <branch>  # set upstream for a new branch
```

---

## Troubleshooting

```{admonition} I cannot push to GitHub
- Verify your remote: `git remote -v`
- If it shows HTTPS and you use SSH, switch it:
  `git remote set-url origin git@github.com:your-username/your-repo.git`
- Test SSH: `ssh -T git@github.com`
```

```{admonition} I committed a file I should ignore
- Add it to `.gitignore`
- Untrack the file without deleting it locally:
  `git rm --cached path/to/file`
- Commit the change: `git commit -m "Stop tracking generated file"`
```

```{admonition} I want to undo the last commit but keep changes
Use: `git reset --soft HEAD~1`
```

```{warning}
Do not commit large data files directly. Consider a data folder excluded by `.gitignore`, Git LFS, or an external data repository with scripted downloads.
```

---

## Checklist

- [ ] Git is installed and my identity is configured.
- [ ] I can create a repository, add files, and make commits.
- [ ] I can push to and pull from GitHub using SSH.
- [ ] I use branches for experiments and keep `main` stable.
- [ ] My repository has a `.gitignore` and clear commit messages.

---

## References

- The Turing Way: Version Control, https://the-turing-way.netlify.app/reproducible-research/version_control.html
- GitHub Docs: Hello World, https://docs.github.com/en/get-started/quickstart/hello-world
- Chacon, S., and Straub, B. (2014). _Pro Git_, https://git-scm.com/book
