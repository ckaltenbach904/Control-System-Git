# Control-System-Git

A practice repository for learning **version control with Git and GitHub** as part of a DevOps course. It is open to students who want to follow along.

## What you will practice

- Cloning a repository
- Creating branches and making commits
- Pushing changes and opening pull requests
- Keeping secrets out of version control

## Getting started

Clone the repository (no login needed, it is public):

```bash
git clone https://github.com/ckaltenbach904/Control-System-Git.git
cd Control-System-Git
```

Create a branch for your work:

```bash
git checkout -b my-feature
```

Commit and push your changes:

```bash
git add .
git commit -m "Describe what you changed"
git push -u origin my-feature
```

Pushing requires you to sign in to GitHub, for example with `gh auth login` (choose HTTPS).

## Security rules

- Never commit passwords, API keys, tokens, SSH keys, or `.env` files.
- The `.gitignore` in this repository blocks the most common secret files, but always check with `git status` before you commit.
- On shared or lab machines, run `gh auth logout` when you are done.

## Repository layout

| File | Purpose |
|---|---|
| `README.md` | This guide |
| `.gitignore` | Files Git should never track |
