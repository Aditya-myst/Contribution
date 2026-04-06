

---

# 🌟 The Ultimate Beginner's Guide to Contributing on GitHub

Contributing to open-source projects can feel intimidating, but it always follows the exact same pattern. This guide explains every single step in plain English, giving you the traditional method **and** the blazing-fast **GitHub CLI** method.

## Prerequisites

Before you start, make sure you have:

1. A [GitHub](https://github.com) account
2. **Git** installed on your computer
3. *(Highly recommended)* **GitHub CLI (`gh`)** installed. It makes contributing 10x easier. [Download it here](https://cli.github.com/) and run:

   ```bash
   gh auth login
   ```

---

## Phase 1: Preparation

### 1. Find an Issue

Before you write any code, find out what needs fixing.

1. Go to a repository on GitHub and click the **Issues** tab
2. Look for tags like `good first issue` or `help wanted`
3. Leave a comment saying: *"I would like to work on this!"*
4. Take note of the issue number (for example, `#105`)

---

## Phase 2: Forking & Cloning (Setting Up Your Computer)

You are not allowed to push code directly to someone else's project. You need your own copy (a **fork**) on your computer.

### Option A: The Fast Way (Using GitHub CLI)

```bash
# Forks the repo, clones it locally, and sets up remotes
gh repo fork ORIGINAL-OWNER/PROJECT-NAME --clone

cd PROJECT-NAME
```

### Option B: The Traditional Way (Web + Git)

1. Click **Fork** on the repository page
2. Clone your fork:

   ```bash
   git clone https://github.com/YOUR-USERNAME/PROJECT-NAME.git
   cd PROJECT-NAME
   ```
3. Add upstream:

   ```bash
   git remote add upstream https://github.com/ORIGINAL-OWNER/PROJECT-NAME.git
   ```

---

## Phase 3: Writing Code

### 2. Create a New Branch

**Golden rule:** NEVER work on the `main` or `master` branch.

```bash
git checkout -b fix/header-color
```

### 3. Install Dependencies and Code

Check `README.md` or `CONTRIBUTING.md`:

```bash
npm install   # or yarn / pip install
```

Then open your editor (e.g., VS Code), make your changes, and fix the issue.

---

## Phase 4: Saving and Uploading

### 4. Check Your Changes

```bash
git status
```

### 5. Stage and Commit

```bash
git add .
git commit -m "fix: change header background color to blue"
```

### 6. Push to GitHub

```bash
git push -u origin fix/header-color
```

---

## Phase 5: The Pull Request (PR)

A pull request means: *"Please merge my changes."*

### Option A: GitHub CLI

```bash
gh pr create
```

* Add a clear title
* In the description, include:

  ```
  Closes #105
  ```

### Option B: GitHub Website

1. Go to your fork
2. Click **Compare & pull request**
3. Add title + description
4. Click **Create pull request**

---

## Phase 6: Handling Feedback (Code Review)

Maintainers may request changes — this is normal.

**⚠️ Do NOT open a new PR**

Just update your branch:

```bash
git add .
git commit -m "apply feedback from code review"
git push
```

Your PR updates automatically.

---

## Phase 7: Cleanup

### 1. Sync Your Local Repo

```bash
git checkout main
git pull upstream main
```

### 2. Delete Your Branch

```bash
git branch -d fix/header-color
git push origin --delete fix/header-color
```

---

## 🎉 Congratulations!

You are now an open-source contributor!
