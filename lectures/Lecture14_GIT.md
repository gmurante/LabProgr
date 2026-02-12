# Version Control with Git
---

## 📚 Introduction: Why Version Control?

### The Nightmare Scenario

Have you ever saved files like this?

```
📁 My Project
  📄 my_code.c
  📄 my_code_v2.c
  📄 my_code_v2_final.c
  📄 my_code_v2_final_ACTUALLY_FINAL.c
  📄 my_code_WORKING.c
  📄 my_code_WORKING_fixed_bug.c
```

**Question for you:** What problems do you see with this approach? Think about:
- How easy is it to find the version you need?
- How do you know what changed between versions?
- What happens if you want to collaborate?

---

### The "Oh No" Moment

**Scenario:**
1. ✅ You spend 3 hours coding
2. ✅ Everything works perfectly
3. 🤔 "Let me add just one small feature..."
4. ❌ Everything breaks
5. 😱 You can't remember what changed
6. 😰 You closed the file (Ctrl+Z won't help)

**Reflection:** Has something like this ever happened to you in any context (schoolwork, creative projects, etc.)? How did you handle it?

---

## 🎯 Learning Objectives

By the end of this session, you will be able to:

1. ✓ Explain why version control is essential for scientific programming
2. ✓ Create a Git repository and make commits
3. ✓ Track changes to your C code
4. ✓ Use basic Git workflow: `add`, `commit`, `status`, `log`, `diff`
5. ✓ Understand local repositories

---

## 🦸 What Git Gives You

Git provides your code with **superpowers**:

- 🕐 **Complete History** - Every change to your project, forever
- ⏮️ **Time Travel** - Go back to any previous version
- 🔬 **Experiment Safely** - Try things without fear
- 👥 **Collaboration** - Work with others seamlessly
- 🛡️ **Safety Net** - Never lose your work

**Think about it:** Which of these would be most valuable for your upcoming assignments?

---

## 🧠 Core Concept: How Git Thinks

Git doesn't track every keystroke. Instead, it takes **snapshots** when you tell it to.

```
Commit 1         Commit 2         Commit 3         Commit 4
   ●──────────────●──────────────●──────────────●
"Initial       "Add input    "Fix bug in   "Add results
 program"       function"      loop"         output"
```

Each snapshot is called a **COMMIT**.

**Analogy:** Commits are like save points in a video game. YOU decide when to save.

---

## 📦 The Three Stages of Git

This is the most important concept to understand:

```
┌─────────────────┐      ┌─────────────────┐      ┌─────────────────┐
│    WORKING      │      │    STAGING      │      │   REPOSITORY    │
│   DIRECTORY     │─────▶│      AREA       │─────▶│    (HISTORY)    │
│                 │      │                 │      │                 │
│  Edit files     │      │  Prepare for    │      │  Permanent      │
│  here           │      │  commit         │      │  snapshots      │
└─────────────────┘      └─────────────────┘      └─────────────────┘
     Your files            git add                  git commit
```

### The Three Zones:

1. **Working Directory** - Where you edit files (your normal folder)
2. **Staging Area** - Files you've prepared to commit (like arranging subjects for a photo)
3. **Repository** - Permanent history of snapshots (the photo album)

**Question:** Why might you want to stage only SOME of your changes instead of committing everything at once?

<details>
<summary>💡 Click for a hint</summary>
Think about when you've fixed a bug AND started a new feature in the same session...
</details>

---

## 💬 What's in a Commit?

Each commit contains:

- 📝 **Your changes** (what code you modified)
- 💬 **A message** describing what you did
- 📅 **Timestamp** (when)
- 👤 **Your name** (who)
- 🔑 **Unique ID** (hash - like a fingerprint)

### Example Commit:

```
Commit: a3f5b91
Author: Maria Rossi
Date: Mon Oct 16 14:23:15 2025
Message: "Add gravity calculation function to nbody.c"

+ double calculate_gravity(double m1, double m2, double r) {
+     return G * m1 * m2 / (r * r);
+ }
```

**Good commit messages:**
- ✅ "Add gravity calculation function to nbody.c"
- ✅ "Fix segmentation fault in main loop"
- ✅ "Remove unused debug print statements"

**Bad commit messages:**
- ❌ "stuff"
- ❌ "fixed it"
- ❌ "asdfgh"

**Golden Rule:** Will you understand this message in 2 weeks?

---

## 🚀 Essential Git Commands

### Starting a Repository

```bash
# Navigate to your project folder
cd my_astro_project

# Initialize Git (creates .git folder)
git init

# Check what Git sees
git status
```

💡 You only run `git init` **ONCE** per project.

---

### The Basic Workflow

This is the cycle you'll repeat constantly:

```bash
# 1. Make changes to your code
#    (edit hello.c in your editor)

# 2. Check what changed
git status

# 3. Stage the changes
git add hello.c

# 4. Create a snapshot
git commit -m "Add user input to hello world program"

# 5. View history
git log
```

**The Cycle:** Edit → Status → Add → Commit → Repeat ♻️

---

### git add - Staging Changes

```bash
# Stage one specific file
git add filename.c

# Stage all C source files
git add *.c

# Stage everything in current directory
git add .
```

**Why staging exists:**
- ✓ Commit related changes together
- ✓ Keep separate changes in separate commits
- ✓ Review before committing
- ✓ Create clean, logical history

**Scenario:** 
- You fixed a bug in `gravity.c` ✅
- You started a new feature in `output.c` 🔨
- Should these be one commit or two?

<details>
<summary>💡 Answer</summary>
Two commits! The bug fix is complete and should be committed separately. The unfinished feature should wait.
</details>

---

### git commit - Saving Snapshots

```bash
# Commit with a message
git commit -m "Fix memory leak in particle allocation"
```

**Tips for good messages:**
- Use present tense verbs: "Add", "Fix", "Remove", "Update"
- Be specific but concise
- Describe WHAT you did, not HOW you feel

**Practice:** What would be a good commit message for:
- Adding a function that calculates distance between two particles?
- Fixing a bug where the program crashes when N=0?
- Removing old commented-out code?

---

### git log - Viewing History

```bash
# See full commit history
git log

# Compact, one-line format (recommended!)
git log --oneline

# See what actually changed
git log -p
```

**Example output:**
```
a3f5b91 Add gravity calculation function
7c2d894 Fix memory leak in particle allocation  
f4e8a33 Create initial N-body structure
2b1c456 Add hello world program
```

The random-looking characters (like `a3f5b91`) are unique IDs for each commit.

---

### git diff - Seeing Changes

```bash
# What changed since last commit?
git diff

# What's staged for the next commit?
git diff --staged
```

**How to read diff output:**
```diff
  int main() {
-     int count = 0;    ← Red: removed
+     int count = 1;    ← Green: added
      printf("Count: %d\n", count);
  }
```

**Pro tip:** Always run `git diff` before `git add` to review your changes!

---

### git show - Time Travel (Safe Mode)

```bash
# See your commit history
git log --oneline

# View a specific commit
git show COMMIT_HASH

# View a file from a previous commit
git show COMMIT_HASH:filename.c
```

This is completely safe - you're just **looking**, not changing anything.

**Use case:** Your code worked yesterday but breaks today. Use `git show` to see what changed!

⚠️ More advanced time travel (checkout, revert) coming next week!

---

## 🚫 The .gitignore File

Not everything should be tracked! Create a `.gitignore` file:

```bash
# Create .gitignore
echo "*.o" > .gitignore
echo "*.out" >> .gitignore  
echo "a.out" >> .gitignore
echo "*.exe" >> .gitignore
```

**What to ignore:**
- 🚫 Compiled binaries (*.o, *.exe, a.out)
- 🚫 Large data files
- 🚫 Temporary files
- 🚫 Personal configuration

**Why?** 
- Binaries are regenerated when you compile
- They change every time (creating pointless history)
- Source code is what matters!

**Question:** Should you commit the `.gitignore` file itself?

<details>
<summary>💡 Answer</summary>
YES! The .gitignore file is part of your project setup and should be version controlled.
</details>

---

## ⏰ When to Commit?

### Commit Often:
- ✅ After each working feature
- ✅ After fixing a bug
- ✅ Before trying something risky
- ✅ At the end of each work session

### Don't:
- ❌ Commit broken/non-compiling code (if possible)
- ❌ Wait until everything is perfect
- ❌ Commit huge changes all at once
- ❌ Mix unrelated changes

**Golden Rule:** *"If you can describe the change in one sentence, it's probably a good commit."*

**Compare:**
```
❌ Bad:  [Huge commit] "Worked on the project"

✅ Good: [Small commit] "Add position update function"
         [Small commit] "Add velocity calculation"  
         [Small commit] "Integrate force computation"
```

---

## 📋 Git for This Course

**Your workflow for each assignment:**

1. Create a Git repository
2. Make an initial commit with basic structure
3. Commit after each significant progress
4. Use meaningful messages
5. Before submitting, check `git log`

**Course Requirements:**
- All assignments must use Git
- Submit `git log --oneline` output with your code
- Minimum 5 commits per project
- Quality commit messages matter!

**Benefits for YOU:**
- 🎯 Recover from mistakes
- 📊 Track your progress
- 🔍 Learn from your history
- 💼 Build professional habits
- ⭐ Valuable skill for internships/jobs!

---

## ⚠️ Common Student Mistakes

### Mistake 1: "I forgot to commit and made 100 changes"
💡 **Solution:** Commit more frequently! Every working feature.

### Mistake 2: "I don't know what to write in messages"
💡 **Solution:** Describe what you did simply: "Add function" or "Fix bug"

### Mistake 3: "I committed the compiled binary"
💡 **Solution:** Create `.gitignore` from the start!

### Mistake 4: "Git seems too complicated"
💡 **Solution:** Start simple! Just use: `add`, `commit`, `status`, `log`

### Mistake 5: "I'm afraid I'll break something"
💡 **Solution:** Local Git is very safe. You can't damage your computer.

**Remember:** Everyone struggles at first. Practice makes perfect!

---

## 🎓 What's Next?

**Today you learned:**
- ✅ Local repositories
- ✅ add, commit, status, log, diff
- ✅ Basic workflow
- ✅ Good practices

**Coming soon:**
- 🌐 GitHub/GitLab (remote repositories)
- 🤝 Collaboration workflows
- 🌳 Branching (parallel development)
- ⏮️ Advanced time travel
- 🔀 Merging

**For now:** Focus on mastering today's basics!

---

## 📖 Quick Reference Cheat Sheet

```bash
# Setup
git init              # Create new repository
git status            # Check current state (use often!)

# Basic Workflow  
git add filename      # Stage a file
git add .             # Stage all changes
git commit -m "msg"   # Save snapshot

# History
git log               # View full history
git log --oneline     # Compact history
git diff              # See unstaged changes
git diff --staged     # See staged changes
git show HASH         # View specific commit

# Help
git --help            # General help
git command --help    # Help for specific command
```

**The 4 commands you'll use most:**
1. `git status` - Check what's happening
2. `git add` - Stage files
3. `git commit` - Take snapshot
4. `git log` - View history

---

## 💻 Hands-On Practice Time!

Now let's put this into practice with three exercises...

---

## 🎯 Exercise 1: Your First Repository

### Setup Check
First, verify Git is installed:

```bash
git --version
```

You should see something like `git version 2.x.x`

### Instructions:

**Step 1:** Create a project folder
```bash
mkdir hello_git
cd hello_git
```

**Step 2:** Initialize Git
```bash
git init
```

**Question:** What did this do? Look for hidden files!

**Step 3:** Check the status
```bash
git status
```

**Observation:** What does Git tell you?

**Step 4:** Create a simple C file

Create `hello.c` with:
```c
#include <stdio.h>

int main() {
    printf("Hello, Git!\n");
    return 0;
}
```

**Step 5:** Check status again
```bash
git status
```

**Question:** What changed? What is Git telling you about hello.c?

**Step 6:** Stage the file
```bash
git add hello.c
```

**Step 7:** Check status again
```bash
git status
```

**Question:** What's different now? What color is the filename?

**Step 8:** Make your first commit
```bash
git commit -m "Add hello world program"
```

**Step 9:** View your history
```bash
git log
```

**Checkpoint:** Show your instructor your `git log` output!

### Reflection Questions:
1. How many times did you use `git status`? Why is this command so useful?
2. What are the three stages you moved your file through?
3. What would happen if you ran `git add` without `git commit`?

---

## 🎯 Exercise 2: Making Multiple Commits

Now let's practice the commit cycle multiple times.

### Part A: Modify and Commit

**Step 1:** Modify `hello.c`

Add a counter variable:
```c
#include <stdio.h>

int main() {
    int count = 1;
    printf("Hello, Git! (run #%d)\n", count);
    return 0;
}
```

**Step 2:** See what changed
```bash
git diff
```

**Question:** Can you identify the lines you added/removed in the diff output?

**Step 3:** Commit this change
```bash
git add hello.c
git commit -m "Add run counter variable"
```

### Part B: Add User Input

**Step 4:** Modify `hello.c` to ask for user's name:
```c
#include <stdio.h>

int main() {
    char name[50];
    printf("What is your name? ");
    scanf("%s", name);
    printf("Hello, %s! Welcome to Git.\n", name);
    return 0;
}
```

**Step 5:** Review, stage, and commit
```bash
git diff          # Review changes
git add hello.c
git commit -m "Add user name input"
```

**Step 6:** View your history
```bash
git log --oneline
```

**Question:** How many commits do you see? Can you read the story of your project?

### Part C: Practice .gitignore

**Step 7:** Compile your program
```bash
gcc hello.c -o hello
```

**Step 8:** Check status
```bash
git status
```

**Observation:** Git sees the `hello` binary! Should we commit it?

**Step 9:** Create `.gitignore`
```bash
echo "hello" > .gitignore
echo "*.o" >> .gitignore
```

**Step 10:** Check status again
```bash
git status
```

**Question:** Where did the binary go? What file does Git now see?

**Step 11:** Commit `.gitignore`
```bash
git add .gitignore
git commit -m "Add gitignore for compiled binaries"
```

**Step 12:** Final history check
```bash
git log --oneline
```

**Checkpoint:** You should have at least 4 commits. Show your instructor!

### Reflection:
- Why is each commit separate rather than one big commit?
- How does `.gitignore` help keep your repository clean?
- What would you write if you added a new feature now?

---

## 🎯 Exercise 3: Exploring History (15 minutes)

Let's practice looking at your project's history.

**Step 1:** View detailed history
```bash
git log -p
```

(Press 'q' to exit when done)

**Question:** Can you see the actual code changes in each commit?

**Step 2:** View a specific commit
```bash
git log --oneline
# Copy the hash of your first commit

git show COMMIT_HASH
# Replace COMMIT_HASH with your actual hash
```

**Observation:** You can see your original "Hello, Git!" code!

**Step 3:** Practice with a new file

Create `notes.txt`:
```
This is my first Git repository.
I learned how to track changes.
```

```bash
git add notes.txt
git commit -m "Add project notes"
```

**Step 4:** Modify and commit again

Add to `notes.txt`:
```
Git will help me manage all my astronomy code.
```

```bash
git diff notes.txt    # See the new line
git add notes.txt
git commit -m "Update notes with course application"
```

**Step 5:** Final history check
```bash
git log --oneline
```

**Question:** How many commits total? Can you trace the evolution of your project?

### Discussion Questions (pair up with a neighbor):
1. Why is having this history useful?
2. When might you want to look at old commits?
3. How often do you think you should commit in a real assignment?

---

## 📝 Homework Assignment

**Create a Git repository for your next C programming assignment.**

### Requirements:

1. ✅ Initial commit with basic program structure
2. ✅ At least 3 commits showing feature additions
3. ✅ Include a `.gitignore` file
4. ✅ Use clear, descriptive commit messages
5. ✅ Submit: A text file with your `git log --oneline` output

### Tips for Success:
- Start your repository BEFORE you start coding
- Commit after each working piece
- Test that your `.gitignore` works by compiling
- Read your `git log` before submitting - does it tell a clear story?

---

## 📚 Additional Resources

**Interactive Learning:**
- Learn Git Branching: https://learngitbranching.js.org/
- Git Visualization: https://git-school.github.io/visualizing-git/

**Reference:**
- Git Cheat Sheet: https://education.github.com/git-cheat-sheet-education.pdf
- Pro Git Book (free): https://git-scm.com/book/en/v2

**When You're Stuck:**
- Git documentation: `git --help`
- Specific command help: `git add --help`
- Google is your friend! (Git has excellent online resources)

---

## 💭 Final Thoughts

**Remember:**
- Git is a skill that improves with practice
- Commit early, commit often
- Don't fear making mistakes - that's what Git is for!
- Every professional programmer uses version control
- You're building habits that will serve you for years

**Next week:** We'll introduce GitHub and remote repositories!

**Questions?** Ask your instructor or teaching assistants!

---

## 📌 Quick Reminder: The 4 Essential Commands

```bash
git status    # What's happening?
git add       # Stage changes
git commit    # Save snapshot
git log       # View history
```

Master these four, and you're 90% there! 🎉
