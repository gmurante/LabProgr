# Advanced Git & GitHub: Collaborative Development

---

## 🎯 Learning Objectives

By the end of this session, you will be able to:

1. ✓ Connect local repositories to remote repositories on GitHub
2. ✓ Understand and use branches to develop features independently
3. ✓ Explain the branching workflow used in professional software development
4. ✓ Create and review pull requests for code collaboration
5. ✓ Apply Git best practices for team-based projects
6. ✓ Handle basic merge conflicts

---

## 📚 Introduction: The Collaboration Challenge

### Scenario 1: The Lost Laptop 💥

Imagine:
- You've been working on your N-body simulation for 2 weeks
- Everything is committed locally (good!)
- Your laptop crashes and won't boot
- You have no backup

**Question:** Even though you used Git, why did you lose your work?

<details>
<summary>💡 Think about it...</summary>

Git is version control, not backup! Your repository only exists on your machine. If your machine fails, the repository is gone too.

**Solution:** Remote repositories (like GitHub) serve as cloud backup.
</details>

---

### Scenario 2: The Team Project

Three students working on an N-Body simulation:

- **Student A** writes gravity calculation functions
- **Student B** writes output/visualization functions  
- **Student C** writes the main integration loop

**Challenge Questions:**
1. How do they combine their code?
2. What if A and B both modify the same file?
3. How do they know what each other is working on?
4. What if someone breaks the code?

**Previous approach:** Email files? Shared Dropbox? Copy-paste?

**Problems with these approaches:**
- ❌ No history of who changed what
- ❌ Easy to overwrite someone else's work
- ❌ Hard to test changes independently
- ❌ No way to review code before merging

**Today's goal:** Learn the professional solution used by Google, NASA, and every software team.

---

## ☁️ Part 1: Remote Repositories

### What's a Remote Repository?

**Quick check:** Before reading on, based on the name "remote repository," what do you think it means?

<details>
<summary>💡 Reveal the concept</summary>

A **remote repository** is a copy of your Git repository stored on another server (like GitHub, GitLab, or Bitbucket).

Think of it like:
- **Local repository** = Photos on your phone
- **Remote repository** = Photos backed up to Google Photos

Both contain the same data, but the remote is accessible from anywhere and serves as backup.
</details>

---

### Local vs Remote: Visual Model

```
Your Computer              GitHub's Servers
┌──────────────┐          ┌──────────────┐
│   Local      │          │   Remote     │
│  Repository  │◄────────►│  Repository  │
│              │          │              │
│  .git folder │          │  Cloud copy  │
└──────────────┘          └──────────────┘
    git push ────►
    ◄──── git pull
         git clone
```

**Key terms:**
- **origin** - The default nickname for your main remote repository
- **push** - Upload your commits to the remote
- **pull** - Download commits from the remote
- **clone** - Make a complete copy of a remote repository

**Reflection question:** Why might you want your commits in two places?

---

### Essential Remote Commands

```bash
# Connect your local repo to GitHub
git remote add origin https://github.com/username/repo.git

# View your remote connections
git remote -v

# Upload your commits to GitHub
git push origin main

# Download commits from GitHub
git pull origin main

# Make a complete copy of a repository
git clone https://github.com/username/repo.git
```

**Understanding the flow:**

1. **First time setup:** Either create locally and add remote, OR clone from GitHub
2. **Daily work:** Edit → commit (you know this!)
3. **Sync:** Push your work, pull others' work

**Question to consider:** In the commands above, what does `origin` represent? What does `main` represent?

<details>
<summary>💡 Answer</summary>

- `origin` = nickname for the remote repository URL (could be anything, but "origin" is convention)
- `main` = the branch name (we'll explore branches next!)
</details>

---

### Three Common Workflows

#### Workflow 1: Start Local, Add Remote
```bash
# You already have a local repo
cd my_project
git init
git add .
git commit -m "Initial commit"

# Create empty repo on GitHub (via web interface)
# Then connect:
git remote add origin https://github.com/you/my_project.git
git push -u origin main
```

#### Workflow 2: Start on GitHub, Clone Down
```bash
# Create repo on GitHub first (via web interface)
# Then clone to your computer:
git clone https://github.com/you/my_project.git
cd my_project
# Work normally, push when ready
```

#### Workflow 3: Join Existing Project
```bash
# Clone someone else's repository
git clone https://github.com/collaborator/their_project.git
cd their_project
# You can now see all their code and history!
```

**Question:** Which workflow would you use for:
- A new individual assignment?
- Joining a team project?
- Continuing work from a different computer?

---

### Practice Checkpoint 🎯

**Before moving on, make sure you understand:**

- [ ] The difference between local and remote repositories
- [ ] What `git push` does
- [ ] What `git pull` does
- [ ] What `git clone` does
- [ ] Why remotes are useful (backup + collaboration)

**Self-check question:** If you `git commit` locally but don't `git push`, can your teammate see your changes?

<details>
<summary>💡 Answer</summary>
No! Commits are local until you push. Your teammate would need to pull AFTER you push to see your changes.
</details>

---

## 🌳 Part 2: Branches - The Key to Collaboration

### The Problem: Working Without Branches

Imagine this timeline:

```
Main codebase (working perfectly) ✅
         │
    You add a feature
         │
    Feature is half-done... 🚧
         │
    URGENT: Bug needs fixing in main code!
         │
    Problem: Main code is now broken! ❌
```

**Discussion question:** How could you:
- Work on a new feature without breaking the main code?
- Allow multiple people to work independently?
- Experiment safely?

**Take a moment:** What solution would you propose?

---

### Introducing Branches

**A branch is a parallel timeline where you can work without affecting the main code.**

```
        Feature Branch (experimental)
       /                            \
●─────●─────●─────●─────●───────────●────●  Main Branch (stable)
    stable         stable          stable
              ↑
         Work happens here
         without affecting main
```

**Key insights:**
1. **main branch** = The stable, working version
2. **feature branches** = Where new development happens
3. **Merging** = Combining a feature branch back into main
4. Branches let multiple people work simultaneously without interference

**Analogy:** Think of branches like parallel universes in science fiction. You can experiment in an alternate timeline. If it works, you merge it into the main timeline. If it fails, you just delete that branch and the main timeline is unaffected.

---

### Understanding Branch Mechanics

**Question:** When you create a branch, what actually happens?

<details>
<summary>💡 Technical insight</summary>

A branch is just a pointer to a commit! Creating a branch doesn't copy all your files - it just creates a new label pointing to the current commit. This is why branches are "lightweight" and fast.

When you make commits on a branch, that branch pointer moves forward, while other branches stay where they were.
</details>

**Visual example:**

```
Before creating branch:
    ●────●────● ← main

After creating branch "feature":
    ●────●────● ← main
              ↑
              feature (same commit as main)

After committing on feature:
    ●────●────● ← main
              ↘
               ●────● ← feature (moved forward)
```

---

### Essential Branch Commands

```bash
# See all branches (* shows current branch)
git branch

# Create a new branch
git branch feature-name

# Switch to a branch
git checkout feature-name

# Create AND switch (shortcut - use this!)
git checkout -b feature-name

# Merge a branch into current branch
git merge feature-name

# Delete a branch (after merging)
git branch -d feature-name
```

**Typical workflow:**
```bash
# Start on main
git checkout main

# Create feature branch
git checkout -b add-visualization

# Work and commit
git add visualization.c
git commit -m "Add particle visualization"

# Switch back to main
git checkout main

# Merge feature into main
git merge add-visualization

# Delete feature branch (no longer needed)
git branch -d add-visualization
```

**Question:** At which point in this workflow is the main branch affected?

<details>
<summary>💡 Answer</summary>
Only at the `git merge` step! Until then, all changes are isolated in the feature branch.
</details>

---

### Branch Naming Best Practices

**Good branch names:**
- ✅ `feature/gravity-calculation`
- ✅ `bugfix/memory-leak-in-loop`
- ✅ `experiment/new-integration-method`
- ✅ `docs/update-readme`

**Poor branch names:**
- ❌ `stuff`
- ❌ `branch1`
- ❌ `test`
- ❌ `my-branch`

**Convention patterns:**
- `feature/` - New functionality
- `bugfix/` or `fix/` - Bug fixes
- `experiment/` - Trying something out
- `docs/` - Documentation changes

**Why good names matter:**
When you run `git branch` and see 10 branches, descriptive names tell you what each one is for!

---

### Branch Best Practices

**Golden Rules:**

1. **Main branch is sacred** 
   - Always working, always compiles
   - Never commit directly to main (in teams)
   
2. **One branch per feature/fix**
   - Keep changes focused
   - Easier to review and merge
   
3. **Branch early, branch often**
   - Branches are free (just pointers!)
   - Don't be afraid to experiment
   
4. **Merge frequently**
   - Don't let branches diverge for weeks
   - Prevents massive conflicts
   
5. **Delete after merging**
   - Keeps repository clean
   - History is preserved in the merge

**When to create a branch?**
- Adding any new feature
- Fixing a bug
- Experimenting with an idea
- Working on homework (yes, even solo!)

**Reflection:** Why might you use branches even when working alone?

<details>
<summary>💡 Consider this</summary>

Even solo, branches let you:
- Try risky changes without breaking your working code
- Work on multiple features in parallel
- Keep a clean history of what changed when
- Practice professional workflows
</details>

---

### Practice Checkpoint 🎯

**Before moving on:**

- [ ] I understand what a branch is (parallel timeline)
- [ ] I know how to create and switch branches
- [ ] I understand why main should stay stable
- [ ] I can explain when to create a branch
- [ ] I know how to merge a branch

**Challenge question:** You're working on `feature/visualization` but realize you need to fix a bug in main. What's your workflow?

<details>
<summary>💡 Suggested approach</summary>

```bash
# You're on feature/visualization
git status  # Make sure work is committed

# Switch to main
git checkout main

# Create bugfix branch
git checkout -b bugfix/output-error

# Fix the bug and commit
git add output.c
git commit -m "Fix incorrect output format"

# Merge into main
git checkout main
git merge bugfix/output-error

# Go back to your feature work
git checkout feature/visualization
```

The key: Your feature work is safely isolated in its branch!
</details>

---

## 🤝 Part 3: Collaborative Workflows

### The GitHub Flow

This is the professional workflow used by teams worldwide:

```
1. Pull latest main branch
   ↓
2. Create feature branch
   ↓
3. Work and commit locally
   ↓
4. Push feature branch to GitHub
   ↓
5. Open Pull Request (PR)
   ↓
6. Team reviews your code
   ↓
7. Address feedback (more commits)
   ↓
8. Merge into main
   ↓
9. Delete feature branch
```

**Key insight:** Notice step 5-7 — the Pull Request. This is GitHub's killer feature!

---

### What is a Pull Request?

**Definition:** A Pull Request (PR) is a request to merge your branch into another branch, with built-in code review.

**But wait...** couldn't you just merge locally?

**Question:** Why add the extra step of a Pull Request? What benefits might it provide?

<details>
<summary>💡 The answer</summary>

Pull Requests enable:
- **Code review** - Teammates check your work before it reaches main
- **Discussion** - Ask questions, suggest improvements
- **Documentation** - Record of WHY changes were made
- **Quality control** - Catch bugs before they affect everyone
- **Knowledge sharing** - Everyone sees what's being added

It's not just about merging - it's about team communication!
</details>

---

### Anatomy of a Pull Request

A Pull Request includes:

📝 **Title & Description**
- What did you change?
- Why did you make these changes?
- Any special testing notes?

💻 **Code Changes**
- Visual diff of all modifications
- Can view file-by-file
- Side-by-side comparison

💬 **Discussion Thread**
- Comments on specific lines
- General feedback
- Questions and answers

✅ **Review System**
- Approve, request changes, or comment
- Can require approvals before merging

🔗 **Commit History**
- All commits in this branch
- Can add more commits to update the PR

**Reflection:** How might this help catch bugs that you miss in your own code?

---

### Creating Effective Pull Requests

**As the Author (Opening a PR):**

✅ **Write clear descriptions**
```markdown
## What
Added gravity calculation function using Newton's law

## Why  
Needed for N-body simulation force computation

## Testing
- Tested with 100 particles
- Verified force vectors are correct
- Checked edge case: particles at same position
```

✅ **Keep PRs focused and small**
- One feature per PR
- Easier to review
- Faster to merge

✅ **Test before opening**
- Code compiles
- No obvious bugs
- Follows project standards

✅ **Respond to feedback graciously**
- Reviewers are trying to help
- Ask clarifying questions
- Update based on comments

**Question:** Why keep PRs small rather than submitting all your work at once?

<details>
<summary>💡 Think about reviewing</summary>

Imagine reviewing:
- **Small PR:** 50 lines changed, 1 new function
  - Quick to understand
  - Easy to spot issues
  - Fast approval
  
- **Large PR:** 500 lines changed, 10 new functions
  - Overwhelming
  - Easy to miss bugs
  - Takes hours to review
  - Reviewer fatigue

Small PRs = better reviews = higher quality code
</details>

---

### Code Review Best Practices

**As the Reviewer:**

✅ **Be kind and constructive**
- ❌ "This code is terrible"
- ✅ "What if we used a different approach here? It might be clearer."

✅ **Ask questions, don't just criticize**
- ❌ "Wrong variable name"
- ✅ "Could you help me understand why you named this variable 'temp'?"

✅ **Suggest specific improvements**
- ❌ "This could be better"
- ✅ "Consider using malloc here instead of a fixed array - it would handle variable particle counts"

✅ **Praise good code!**
- "Nice optimization here!"
- "This is really clear and well-commented"
- "Good catch on that edge case"

✅ **Check functionality, not perfection**
- Does it work?
- Is it maintainable?
- Does it solve the problem?

**Golden rule:** The goal is better code and team learning, not winning arguments!

**Reflection:** How would you feel receiving these different types of feedback? How does that inform how you should review others' code?

---

### Practice Checkpoint 🎯

**Before moving on:**

- [ ] I understand the GitHub Flow workflow
- [ ] I know what a Pull Request is
- [ ] I can explain why PRs are valuable
- [ ] I know how to write a good PR description
- [ ] I understand constructive code review

**Scenario question:** Your teammate opens a PR with 20 new functions added. What should you suggest?

<details>
<summary>💡 Considerate response</summary>

"This is great work! To make it easier to review, could we break this into smaller PRs? Maybe:
- PR 1: Input parsing functions
- PR 2: Calculation functions  
- PR 3: Output functions

This way we can review and merge each piece thoroughly. What do you think?"

This respects their work while improving the process.
</details>

---

## ⚔️ Part 4: Handling Merge Conflicts

### What's a Merge Conflict?

**Scenario:**

```
On main branch:
    printf("Hello World\n");

On your branch:
    printf("Hello Universe\n");

On teammate's branch (merged first):
    printf("Hello Git\n");
```

**Question:** When you try to merge your branch into main, what should Git do?

<details>
<summary>💡 The dilemma</summary>

Git doesn't know which version to keep:
- Main has "Hello Git" (from teammate)
- Your branch has "Hello Universe"
- Same line, different content!

Git says: "You decide - I'll mark the conflict for you."
</details>

---

### Understanding Conflict Markers

Git adds special markers to show both versions:

```c
<<<<<<< HEAD (current branch)
printf("Hello Universe\n");
=======
printf("Hello Git\n");
>>>>>>> feature-branch (incoming branch)
```

**Breaking it down:**
- `<<<<<<< HEAD` - Start of your version
- `=======` - Separator
- `>>>>>>> feature-branch` - End of their version

**Your job:** 
1. Decide which to keep (or combine them)
2. Remove all the markers
3. Commit the resolution

---

### Resolving Conflicts: Step by Step

**Example conflict in `output.c`:**

```c
void print_particles(Particle *p, int n) {
<<<<<<< HEAD
    printf("=== Particle Data ===\n");
=======
    printf("Particle positions:\n");
>>>>>>> feature/improve-output
    for (int i = 0; i < n; i++) {
        printf("Particle %d: x=%.2f y=%.2f\n", 
               i, p[i].x, p[i].y);
    }
}
```

**Resolution approaches:**

**Option 1:** Keep your version
```c
void print_particles(Particle *p, int n) {
    printf("=== Particle Data ===\n");
    for (int i = 0; i < n; i++) {
        printf("Particle %d: x=%.2f y=%.2f\n", 
               i, p[i].x, p[i].y);
    }
}
```

**Option 2:** Keep their version
```c
void print_particles(Particle *p, int n) {
    printf("Particle positions:\n");
    for (int i = 0; i < n; i++) {
        printf("Particle %d: x=%.2f y=%.2f\n", 
               i, p[i].x, p[i].y);
    }
}
```

**Option 3:** Combine both (might be best!)
```c
void print_particles(Particle *p, int n) {
    printf("=== Particle Data ===\n");
    printf("Particle positions:\n");
    for (int i = 0; i < n; i++) {
        printf("Particle %d: x=%.2f y=%.2f\n", 
               i, p[i].x, p[i].y);
    }
}
```

**After resolving:**
```bash
git add output.c
git commit -m "Resolve merge conflict in print_particles"
```

**Question:** Which resolution option would you choose and why?

---

### Preventing Merge Conflicts

**Strategies that minimize conflicts:**

1. **Merge frequently**
   - Don't let branches diverge for weeks
   - Small conflicts are easier than large ones

2. **Communicate with your team**
   - "I'm working on the output functions"
   - Avoid two people editing the same code

3. **Pull often**
   - Start each day with `git pull`
   - Stay synchronized

4. **Keep PRs small**
   - Faster to review and merge
   - Less time for conflicts to develop

5. **Coordinate file ownership**
   - Student A: input module
   - Student B: calculation module
   - Student C: output module

**Philosophy:** Conflicts are normal, not failures. They're Git saying "two people had different ideas - discuss and decide!"

---

### Practice Checkpoint 🎯

**Before moving on:**

- [ ] I understand what causes merge conflicts
- [ ] I can identify conflict markers
- [ ] I know how to resolve conflicts
- [ ] I understand prevention strategies
- [ ] I'm not afraid of conflicts!

**Scenario:** You and a teammate both modified the same function. When you try to merge, there's a conflict. You look at both versions and realize your teammate's approach is better. What do you do?

<details>
<summary>💡 The mature approach</summary>

1. Keep their version (delete yours)
2. Remove conflict markers
3. Commit: "Resolve conflict - use teammate's improved approach"
4. Optional: Comment in the PR thanking them for the better solution

Code review and conflict resolution are collaborative, not competitive!
</details>

---

## 📋 Part 5: Best Practices for Large Projects

### Recommended Workflow for This Course

**Individual Assignments:**
```bash
# 1. Create repo on GitHub first
# 2. Clone to your computer
git clone https://github.com/you/assignment-name.git

# 3. Create feature branches for each component
git checkout -b feature/input-parser
# Work and commit

git checkout main
git checkout -b feature/calculations
# Work and commit

# 4. Merge features when complete
git checkout main
git merge feature/input-parser
git push origin main

# 5. Repeat for each feature
```

**Why use branches even when working alone?**
- Practice professional workflow
- Safely experiment
- Clean history
- Easier debugging (isolate when bugs appeared)

---

### Team Project Workflow

**Setup (One person does this):**
```bash
# 1. Create repo on GitHub
# 2. Add teammates as collaborators (Settings → Collaborators)
# 3. Everyone else clones:
git clone https://github.com/team/project.git
```

**Daily workflow (Everyone):**
```bash
# Start each work session
git checkout main
git pull origin main

# Create feature branch
git checkout -b feature/your-feature

# Work and commit
git add files
git commit -m "Clear message"

# Push your branch
git push origin feature/your-feature

# Open PR on GitHub
# Team reviews
# Merge after approval

# Pull merged changes
git checkout main
git pull origin main
```

**Key principles:**
- Everyone pulls main before starting
- Work on separate branches
- Use PRs for all merges
- Review each other's code
- Merge frequently

---

### The .gitignore File for Teams

**Critical:** Everyone must use the same .gitignore!

**For C projects:**
```bash
# Compiled binaries
*.o
*.out
*.exe
a.out
main

# Editor files (different editors, different configs)
.vscode/
.idea/
*.swp
*~
.DS_Store

# Large data files
*.dat
*.csv
simulation_output/
results/

# Debug files
*.dSYM/
core
```

**Pro tip:** Put .gitignore in your FIRST commit, before any code!

**Why this matters:**
- Prevents committing binaries
- Avoids editor conflicts
- Keeps repo size manageable
- Everyone has consistent experience

**Question:** What happens if one person commits .o files and another has them in .gitignore?

<details>
<summary>💡 The problem</summary>

Once a file is tracked by Git, .gitignore won't ignore it anymore! You'd have to:
```bash
git rm --cached *.o  # Remove from Git (but keep locally)
```

Better to .gitignore from the start!
</details>

---

### The README.md: Your Project's Documentation

**Every repository should have a README:**

```markdown
# N-Body Simulation

## Description
Gravitational N-body simulation using 4th-order Runge-Kutta integration.

## Team Members
- Alice (input parsing & validation)
- Bob (force calculations)
- Carol (integration & output)

## Compilation
```bash
gcc -O3 -fopenmp -o nbody main.c gravity.c integrator.c -lm
```

## Usage
```bash
./nbody input.dat 1000 0.01
# Arguments: input_file, num_steps, timestep
```

## Features
- OpenMP parallelization
- Energy conservation checking
- VTK output for visualization

## Dependencies
- GCC with OpenMP support
- GSL (GNU Scientific Library)

## License
MIT License
```

**Why README matters:**
- First thing people see on GitHub
- Helps teammates onboard
- Shows professionalism
- Future employers will look!

**Question:** What information is essential in a scientific computing project README?

---

### Common Collaborative Mistakes (And Fixes)

**Mistake 1: Working directly on main**
```bash
# ❌ Bad
git checkout main
# edit files
git commit -m "Add feature"
git push origin main  # Might fail if teammate pushed!
```

```bash
# ✅ Good
git checkout -b feature/new-feature
# edit files
git commit -m "Add feature"
git push origin feature/new-feature
# Open PR
```

**Mistake 2: Never pulling**
```bash
# ❌ Bad - work for 3 days without pulling
git push  # Rejected! Conflicts!
```

```bash
# ✅ Good - pull every day
git checkout main
git pull origin main
git checkout my-feature-branch
# Continue working
```

**Mistake 3: Huge, unfocused PRs**
```bash
# ❌ Bad PR title
"Fixed stuff and added things"
# 500 lines changed across 20 files
```

```bash
# ✅ Good PRs
PR 1: "Add input validation for particle data" (50 lines, 2 files)
PR 2: "Implement force calculation function" (80 lines, 1 file)
PR 3: "Add unit tests for gravity module" (100 lines, 2 files)
```

**Mistake 4: Not communicating**
- Team members duplicate work
- Massive conflicts at merge time
- Confusion about project status

**✅ Solution:** 
- Daily stand-ups (even 5 minutes)
- Use GitHub Issues to track work
- Comment on PRs actively

**Mistake 5: Afraid of conflicts**
- Waiting weeks to merge
- Conflicts grow larger
- More scary!

**✅ Solution:**
- Merge daily if possible
- Small conflicts are easy
- Don't fear them!

---

### Practice Checkpoint 🎯

**Final understanding check:**

- [ ] I know the workflow for individual projects
- [ ] I know the workflow for team projects
- [ ] I understand why .gitignore matters for teams
- [ ] I know what makes a good README
- [ ] I can identify and avoid common mistakes

**Reflection:** Think about your upcoming team project. What Git practices will be most important for your team's success?

---

## 💻 Hands-On Exercises

---

## 🎯 Exercise 1: Your First Remote Repository 

### Learning Goal
Master the clone → edit → commit → push workflow

### Part A: Create Repository on GitHub

**Step 1:** Navigate to https://github.com

**Step 2:** Click the "+" icon (top right) → "New repository"

**Step 3:** Repository settings:
- Name: `astro-lab-test`
- Description: `Testing Git and GitHub workflow`
- Visibility: Public (or Private if you prefer)
- ✅ Check "Add a README file"

**Step 4:** Click "Create repository"

**Observation:** What did GitHub create for you automatically?

---

### Part B: Clone to Your Computer

**Step 5:** On your repo page, click the green "Code" button

**Step 6:** Copy the HTTPS URL (should look like: `https://github.com/username/astro-lab-test.git`)

**Step 7:** In your terminal:
```bash
cd ~/Documents  # or wherever you keep projects
git clone <paste-URL-here>
cd astro-lab-test
```

**Step 8:** Explore what you got:
```bash
ls -la           # See .git folder and README.md
git log          # See the initial commit
git remote -v    # See the connection to GitHub
git status       # Should say "nothing to commit, working tree clean"
```

**Question:** What is "origin"? Look at the output of `git remote -v` and think about what it represents.

---

### Part C: Make Changes and Push

**Step 9:** Create a simple C program

Create `hello.c`:
```c
#include <stdio.h>

int main() {
    printf("Hello from GitHub!\n");
    return 0;
}
```

**Step 10:** Use your Git knowledge:
```bash
git status       # What does Git tell you?
git add hello.c
git status       # How did it change?
git commit -m "Add hello world program"
git status       # What now?
```

**Step 11:** Upload to GitHub:
```bash
git push origin main
```

**Watch the output!** Git tells you what it's doing.

**Step 12:** Verify on GitHub:
- Refresh your repository page
- You should see `hello.c` appear!
- Click on "commits" (should show 2 commits now)
- Click on the commit message to see the changes

**Reflection:** You just backed up your code to the cloud! How does this feel different from local-only Git?

---

### Part D: Make Changes on GitHub (Web Interface)

**Step 13:** On GitHub, click `README.md`

**Step 14:** Click the pencil icon ✏️ (edit button)

**Step 15:** Add a line:
```markdown
## My First GitHub Repository

This is my first GitHub repository for the Astronomy Lab course!
```

**Step 16:** Scroll down, add commit message: `Update README with course info`

**Step 17:** Click "Commit changes"

**Step 18:** Pull changes to your computer:
```bash
git pull origin main
```

**Step 19:** Verify locally:
```bash
cat README.md    # See the changes you made on GitHub!
git log --oneline  # See the commit made on GitHub
```

---

### Checkpoint Questions ✅

**Before moving on, make sure you can answer:**

1. What's the difference between `clone` and `pull`?
2. When would you use `push`? When would you use `pull`?
3. What happens if you forget to pull before making changes locally?

<details>
<summary>💡 Check your answers</summary>

1. **clone** = First time, makes complete copy; **pull** = Updates existing repo
2. **push** = Upload your commits to GitHub; **pull** = Download others' commits from GitHub
3. You might have conflicts when you try to push! Always pull first when collaborating.
</details>

**Success criteria:**
- ✅ Your repository exists on GitHub
- ✅ You can clone it to your computer
- ✅ You can push local changes to GitHub
- ✅ You can pull remote changes to your computer
- ✅ You understand origin and main

---

## 🎯 Exercise 2: Branching Workflow 

### Learning Goal
Master creating, switching, and merging branches

### Part A: Create a Feature Branch

**Step 1:** Check your current branch
```bash
git branch
```
You should see: `* main` (the * shows your current branch)

**Step 2:** Create and switch to a new branch
```bash
git checkout -b add-calculation
```

**Step 3:** Verify you switched
```bash
git branch
```
Now you should see: `* add-calculation`

**Understanding check:** What just happened? You created a parallel timeline!

---

### Part B: Develop on Your Branch

**Step 4:** Create a new file `calc.c`:

```c
#include <stdio.h>

double add(double a, double b) {
    return a + b;
}

int main() {
    printf("5 + 3 = %.2f\n", add(5, 3));
    return 0;
}
```

**Step 5:** Commit on your branch
```bash
git status       # See calc.c as untracked
git add calc.c
git commit -m "Add calculation function with addition"
```

**Step 6:** Add a multiply function to `calc.c`:

```c
#include <stdio.h>

double add(double a, double b) {
    return a + b;
}

double multiply(double a, double b) {
    return a * b;
}

int main() {
    printf("5 + 3 = %.2f\n", add(5, 3));
    printf("5 * 3 = %.2f\n", multiply(5, 3));
    return 0;
}
```

**Step 7:** Commit again
```bash
git add calc.c
git commit -m "Add multiply function"
```

**Step 8:** Check your branch history
```bash
git log --oneline
```

You should see both new commits plus the earlier ones.

---

### Part C: Switch Between Branches (The Magic!)

**Step 9:** Switch back to main
```bash
git checkout main
```

**Step 10:** Look around
```bash
ls           # calc.c doesn't exist here!
cat calc.c   # Error: no such file
git log --oneline    # Your new commits aren't here!
```

**Moment of wonder:** Where did `calc.c` go? Is it lost?

**Step 11:** Switch back to your feature branch
```bash
git checkout add-calculation
ls           # calc.c is back!
cat calc.c   # All your code is here!
```

**Key Insight:** Each branch is a separate timeline. Files exist in one branch but not another. This is the power of branches!

**Question:** Try compiling calc.c on your feature branch:
```bash
gcc calc.c -o calc
./calc
```

Does it work? Now switch to main and try running `./calc`. What happens?

---

### Part D: Merge Your Feature

**Step 12:** Switch to main (the destination for your merge)
```bash
git checkout main
```

**Step 13:** Merge your feature branch
```bash
git merge add-calculation
```

Git will show you what was merged. Look for "Fast-forward" in the output.

**Step 14:** Verify the merge
```bash
ls           # calc.c now exists on main!
git log --oneline    # All commits from both branches!
cat calc.c   # Your code is here now
```

**Step 15:** Push to GitHub
```bash
git push origin main
```

**Step 16:** Delete the feature branch (locally)
```bash
git branch -d add-calculation
git branch   # Only main remains
```

**Don't worry!** Your commits are still there - they're now part of main's history.

**Step 17:** Visualize the history
```bash
git log --oneline --graph --all
```

See how Git shows the branch and merge?

---

### Part E: Verify on GitHub

**Step 18:** Go to your GitHub repository page and refresh

**Step 19:** Click on "commits" - you should see:
- Your initial commit
- Your hello.c commit
- Your two calc.c commits
- All in one timeline!

**Step 20:** Click on "branches" in the repo tabs
- You should see only "main" branch
- The feature branch only existed locally and we deleted it

**Challenge question:** What would have happened if you pushed the feature branch to GitHub before merging?

<details>
<summary>💡 Think about it</summary>

```bash
git push origin add-calculation
```

This would create the branch on GitHub too! Then you could open a Pull Request (which we'll do next). The branch would exist both locally and remotely.
</details>

---

### Checkpoint Questions ✅

**Test your understanding:**

1. Why did calc.c disappear when you switched to main?
2. What's the advantage of developing on a branch vs. committing directly to main?
3. When would you delete a branch? When would you keep it?
4. What does "Fast-forward" merge mean?

<details>
<summary>💡 Check your answers</summary>

1. Because calc.c only existed in the add-calculation branch timeline, not in main's timeline (until the merge)
2. Branches let you experiment safely - if something breaks, main is unaffected. You can try multiple approaches in parallel.
3. Delete after merging (work is complete). Keep if still developing or want to push to GitHub for a PR.
4. "Fast-forward" means main simply moved forward to include your commits - no actual "merging" of divergent code was needed because main hadn't changed.
</details>

**Success criteria:**
- ✅ You can create branches
- ✅ You understand each branch is a separate timeline
- ✅ You can switch between branches
- ✅ You can merge branches
- ✅ You understand when to delete branches

---

## 🎯 Exercise 3: Your First Pull Request 

### Learning Goal
Experience the professional PR workflow

### Part A: Create Feature Branch and Push to GitHub

**Step 1:** Make sure you're on main and it's up to date
```bash
git checkout main
git pull origin main
```

**Step 2:** Create a new branch for a feature
```bash
git checkout -b feature/improve-output
```

**Why the name format?** `feature/` prefix is a convention showing this is a new feature.

**Step 3:** Modify `calc.c` to improve the output formatting:

```c
#include <stdio.h>

double add(double a, double b) {
    return a + b;
}

double multiply(double a, double b) {
    return a * b;
}

int main() {
    printf("=== Simple Calculator ===\n");
    printf("Addition:       5 + 3 = %.2f\n", add(5, 3));
    printf("Multiplication: 5 * 3 = %.2f\n", multiply(5, 3));
    printf("========================\n");
    return 0;
}
```

**Step 4:** Commit your changes
```bash
git add calc.c
git commit -m "Improve output formatting with clear labels and borders"
```

**Step 5:** Push this branch to GitHub
```bash
git push origin feature/improve-output
```

Git might suggest setting upstream - that's fine! Your branch now exists on GitHub.

---

### Part B: Open a Pull Request on GitHub

**Step 6:** Go to your repository on GitHub

**Step 7:** You'll see a yellow banner at the top:
```
feature/improve-output had recent pushes X minutes ago
[Compare & pull request]
```

Click the green "Compare & pull request" button!

**If you don't see the banner:**
- Click "Pull requests" tab
- Click "New pull request"
- Select your branch from the dropdown

**Step 8:** Fill out the PR form:

**Title:**
```
Improve output formatting
```

**Description:**
```markdown
## What changed
Improved the readability of calculator output by:
- Adding a header and footer border
- Adding descriptive labels to each calculation
- Making it clear what operation is being performed

## Why
The original output was bare numbers without context. This makes it 
easier to understand at a glance.

## Testing
- Compiled with: `gcc calc.c -o calc`
- Ran program and verified output is clear
- Screenshot of output (if you want to add one!)

## Screenshot
```
=== Simple Calculator ===
Addition:       5 + 3 = 8.00
Multiplication: 5 * 3 = 15.00
========================
```
```

**Step 9:** Click "Create pull request"

**Congratulations!** You just opened your first PR! 🎉

---

### Part C: Review Your Own PR (Practice)

In real teams, someone else reviews your PR. For practice, you'll review your own.

**Step 10:** Look at the "Files changed" tab
- See the side-by-side diff
- Lines in red = removed
- Lines in green = added
- Notice how easy it is to see exactly what changed

**Step 11:** Add a comment on a specific line
- Hover over a line number in the diff
- Click the blue "+" that appears
- Write a comment: "This header really improves readability!"
- Click "Add single comment"

**Step 12:** Go back to the "Conversation" tab

You can see:
- The PR description
- All commits in this branch
- Your comment
- The merge button (green, waiting)

---

### Part D: Merge Your PR

**Step 13:** Click the green "Merge pull request" button

**Step 14:** Add a merge commit message (or use the default)

**Step 15:** Click "Confirm merge"

**Step 16:** Observe what GitHub shows:
```
✓ Pull request successfully merged and closed
```

**Step 17:** Optional - Click "Delete branch" button

This deletes the branch on GitHub (but your local copy still exists).

---

### Part E: Sync Your Local Repository

**Step 18:** In your terminal, switch to main
```bash
git checkout main
```

**Step 19:** Pull the merged changes
```bash
git pull origin main
```

**Step 20:** Verify everything
```bash
git log --oneline    # See the merge commit
cat calc.c           # See your improved formatting
gcc calc.c -o calc
./calc               # Run and see the pretty output!
```

**Step 21:** Clean up your local feature branch
```bash
git branch -d feature/improve-output
git branch           # Should only show main now
```

---

### Part F: Understanding the PR Flow

**Reflect on what just happened:**

1. You created a branch locally
2. You pushed it to GitHub
3. You opened a PR (requesting to merge into main)
4. You reviewed the changes
5. You merged (in a real team, others would review first)
6. You pulled the merged code back to your local main
7. You cleaned up branches

**This is the professional workflow!** Google, Microsoft, NASA - they all do this.

**Question:** What would have been different if a teammate was reviewing your PR instead of you?

<details>
<summary>💡 Real team scenario</summary>

Your teammate would:
1. See a notification about your PR
2. Review your code and description
3. Leave comments or ask questions
4. You would respond and possibly make changes
5. Push more commits to address feedback
6. They would approve when satisfied
7. Then you (or they) would merge

The PR stays open during this back-and-forth conversation!
</details>

---

### Advanced Challenge (If Time Permits)

**Challenge:** Create another feature branch, add a subtraction function, and open a PR but DON'T merge it yet.

```bash
git checkout main
git pull origin main
git checkout -b feature/add-subtraction

# Add to calc.c:
double subtract(double a, double b) {
    return a - b;
}

# Add to main():
printf("Subtraction:    5 - 3 = %.2f\n", subtract(5, 3));

git add calc.c
git commit -m "Add subtraction function"
git push origin feature/add-subtraction
```

Open a PR for this on GitHub. In the next session, you can pair with a classmate to review each other's open PRs!

---

### Checkpoint Questions ✅

**Test your understanding:**

1. What's the difference between merging locally and merging via a PR?
2. Why use PRs instead of just pushing directly to main?
3. How could PRs help in team projects?
4. Can you add more commits to a PR after opening it?

<details>
<summary>💡 Check your answers</summary>

1. **Local merge:** Just you, immediate. **PR merge:** Team reviews first, discussion happens, better for collaboration.
2. PRs enable code review, catching bugs before they reach main, and documenting decisions.
3. PRs let teammates review each other's work, ask questions, ensure code quality, and stay informed about changes.
4. YES! Just push more commits to the same branch and they'll appear in the PR automatically.
</details>

**Success criteria:**
- ✅ You can create a branch and push it to GitHub
- ✅ You can open a Pull Request
- ✅ You understand the PR review process
- ✅ You can merge PRs
- ✅ You can sync local and remote after merging

---

## 🎯 Exercise 4: Handling Merge Conflicts 

### Learning Goal
Practice resolving conflicts safely

### Part A: Setup a Conflict Scenario

**Step 1:** Make sure you're on main
```bash
git checkout main
git pull origin main
```

**Step 2:** Create two branches
```bash
git checkout -b version-a
git checkout main
git checkout -b version-b
```

---

### Part B: Create Conflicting Changes

**Step 3:** Work on version-a first
```bash
git checkout version-a
```

**Step 4:** Modify `hello.c`:
```c
#include <stdio.h>

int main() {
    printf("Hello from Version A!\n");
    printf("This is the astronomy lab course.\n");
    return 0;
}
```

**Step 5:** Commit on version-a
```bash
git add hello.c
git commit -m "Update greeting - version A"
```

**Step 6:** Switch to version-b
```bash
git checkout version-b
```

**Notice:** hello.c is back to its original content! The changes are in version-a only.

**Step 7:** Make DIFFERENT changes to `hello.c`:
```c
#include <stdio.h>

int main() {
    printf("Hello from Version B!\n");
    printf("Welcome to computational astrophysics.\n");
    return 0;
}
```

**Step 8:** Commit on version-b
```bash
git add hello.c
git commit -m "Update greeting - version B"
```

---

### Part C: Create and Resolve the Conflict

**Step 9:** Merge version-a into main (this will work fine)
```bash
git checkout main
git merge version-a
```

No problem! main now has version A's changes.

**Step 10:** Try to merge version-b (this will conflict!)
```bash
git merge version-b
```

**Git will say:**
```
Auto-merging hello.c
CONFLICT (content): Merge conflict in hello.c
Automatic merge failed; fix conflicts and then commit the result.
```

**Don't panic!** This is normal. Git is asking for your help.

**Step 11:** Check the status
```bash
git status
```

Git tells you which files have conflicts.

**Step 12:** Open `hello.c` in your editor

You'll see something like:
```c
#include <stdio.h>

int main() {
<<<<<<< HEAD
    printf("Hello from Version A!\n");
    printf("This is the astronomy lab course.\n");
=======
    printf("Hello from Version B!\n");
    printf("Welcome to computational astrophysics.\n");
>>>>>>> version-b
    return 0;
}
```

**Understanding the markers:**
- `<<<<<<< HEAD` - Start of the current branch (main) version
- `=======` - Separator
- `>>>>>>> version-b` - End of the incoming branch version

---

### Part D: Resolve the Conflict

**Step 13:** Decide how to resolve. Let's combine both ideas:

Edit `hello.c` to:
```c
#include <stdio.h>

int main() {
    printf("Hello from GitHub!\n");
    printf("This is the astronomy lab course.\n");
    printf("Welcome to computational astrophysics.\n");
    return 0;
}
```

**Remove ALL conflict markers** (`<<<<<<<`, `=======`, `>>>>>>>`).

**Step 14:** Test that it compiles
```bash
gcc hello.c -o hello
./hello
```

Make sure it works!

**Step 15:** Stage the resolved file
```bash
git add hello.c
```

**Step 16:** Check status
```bash
git status
```

Git should say "All conflicts fixed but you are still merging."

**Step 17:** Complete the merge
```bash
git commit -m "Resolve merge conflict between version-a and version-b"
```

**Step 18:** View the history
```bash
git log --oneline --graph
```

You can see the merge and both branches coming together!

---

### Part E: Push and Clean Up

**Step 19:** Push to GitHub
```bash
git push origin main
```

**Step 20:** Delete feature branches
```bash
git branch -d version-a
git branch -d version-b
```

**Step 21:** Look at the commit on GitHub
- Go to your repository
- Click on the merge conflict resolution commit
- See how GitHub shows what you changed

---

### Reflection Questions

**Think about the conflict you just resolved:**

1. What caused the conflict?
2. How did Git help you resolve it?
3. What would happen if you kept only version A? Only version B?
4. How does combining both versions demonstrate collaboration?

**Discussion:** In a real team scenario, how would you decide which version to keep or how to combine them?

<details>
<summary>💡 Real-world approach</summary>

In a real team:
1. You'd look at both versions
2. Consider the intent of each change
3. Discuss with the teammate who wrote the other version
4. Combine the best ideas from both
5. Test thoroughly
6. Document your decision in the commit message

Communication is key! Don't just pick one arbitrarily.
</details>

---

### Checkpoint Questions ✅

**Before moving on:**

1. What are the conflict markers and what do they mean?
2. What steps do you take to resolve a conflict?
3. How can you prevent conflicts?
4. Are conflicts a sign of failure?

<details>
<summary>💡 Check your answers</summary>

1. `<<<<<<< HEAD` (your version), `=======` (separator), `>>>>>>> branch` (their version)
2. Open file → Choose resolution → Remove markers → Test → Stage → Commit
3. Frequent merging, good communication, work on different files when possible
4. NO! Conflicts are normal when collaborating. They're Git saying "two ideas exist - you decide!"
</details>

**Success criteria:**
- ✅ You can identify a merge conflict
- ✅ You can read conflict markers
- ✅ You can resolve conflicts
- ✅ You're not afraid of conflicts!

---

## 📚 Summary & Best Practices

### The Complete GitHub Workflow

**For individual work:**
```
1. Create repo on GitHub
2. Clone to computer
3. Create feature branch for each component
4. Work, commit, push branch
5. Open PR (even for your own review)
6. Merge PR
7. Pull main, delete feature branch
8. Repeat
```

**For team projects:**
```
1. One person creates repo, adds teammates as collaborators
2. Everyone clones
3. Before starting work: git pull origin main
4. Create feature branch
5. Work and commit
6. Push feature branch to GitHub
7. Open PR
8. Teammates review (constructive feedback!)
9. Address feedback with more commits
10. Merge after approval
11. Everyone pulls main
12. Repeat
```

---

### Golden Rules

**Rule 1: Main branch is sacred**
- Always working
- Always compiles
- Never commit directly (in teams)

**Rule 2: Pull before you push**
- Start each session: `git pull origin main`
- Before pushing: `git pull origin main`
- Prevents conflicts and rejected pushes

**Rule 3: Branch early and often**
- One branch per feature/fix
- Branches are free!
- Keep main stable

**Rule 4: Commit messages matter**
- Clear and descriptive
- Present tense ("Add" not "Added")
- Explain what and why

**Rule 5: Small, focused PRs**
- Easy to review
- Fast to merge
- Fewer conflicts

**Rule 6: Review constructively**
- Be kind
- Ask questions
- Suggest improvements
- Praise good code

**Rule 7: Merge frequently**
- Don't let branches diverge
- Small conflicts > large conflicts
- Stay synchronized

---

### Common Commands Quick Reference

```bash
# Remote operations
git clone <url>              # First time - copy repo
git push origin <branch>     # Upload commits
git pull origin <branch>     # Download commits
git remote -v                # Show remotes

# Branch operations
git branch                   # List branches
git checkout -b <name>       # Create and switch
git checkout <name>          # Switch branch
git merge <branch>           # Merge into current
git branch -d <name>         # Delete branch

# Status and history
git status                   # Current state
git log --oneline --graph    # Visual history
git diff                     # See changes

# Conflict resolution
# 1. Open conflicted file
# 2. Find <<<<<<< markers
# 3. Edit to resolve
# 4. Remove markers
# 5. git add <file>
# 6. git commit
```

---


# 🚀 Looking Ahead: Team Project example

## Collaborative N-Body Simulation

**Project Structure (3-person teams):**

**Base:** Instructor provides simple working N-body code

**Your enhancements (each on separate branch):**

**Student A - Input System**
- Branch: `feature/input-parser`
- Read particle data from files
- Validate input
- Handle errors gracefully

**Student B - Visualization**
- Branch: `feature/visualization`
- Output data for plotting
- Create Python/gnuplot scripts
- Generate animations

**Student C - Performance**
- Branch: `feature/openmp-parallel`
- Add OpenMP parallelization
- Benchmark performance
- Document speedup

**Integration:**
- Each person opens PR
- Team reviews each PR (minimum 2 comments)
- Merge after approval
- Combine all features into final product

---

## 📖 Additional Resources

### Learning More

**Interactive Tutorials:**
- GitHub Skills: https://skills.github.com/
- Learn Git Branching: https://learngitbranching.js.org/
- Git Visualization: https://git-school.github.io/visualizing-git/

**Documentation:**
- GitHub Docs: https://docs.github.com/
- Pro Git Book (free): https://git-scm.com/book/en/v2
- Understanding GitHub Flow: https://guides.github.com/introduction/flow/

**Videos:**
- GitHub YouTube Channel: https://www.youtube.com/github
- Git and GitHub for Poets: https://www.youtube.com/playlist?list=PLRqwX-V7Uu6ZF9C0YMKuns9sLDzK6zoiV

**Code Review:**
- How to Write the Perfect PR: https://github.blog/2015-01-21-how-to-write-the-perfect-pull-request/
- Google's Code Review Guidelines: https://google.github.io/eng-practices/review/

**Advanced Topics (when ready):**
- Git Hooks: https://git-scm.com/book/en/v2/Customizing-Git-Git-Hooks
- GitHub Actions: https://docs.github.com/en/actions
- Git Internals: https://git-scm.com/book/en/v2/Git-Internals-Plumbing-and-Porcelain

---


## ❓ Questions & Discussion

**Common questions students ask:**

### "What if I accidentally push sensitive data to GitHub?"

**Answer:** 
1. Immediately change any passwords/keys
2. Delete the file: `git rm sensitive_file`
3. Commit and push
4. For history cleaning: Ask instructor (it's complex)
5. Prevention: Use .gitignore from the start!

### "Can I use Git for non-code files?"

**Answer:** Yes! Git works with any text files:
- LaTeX documents
- Markdown notes
- Configuration files
- Data analysis scripts

Avoid: Large binary files (videos, huge datasets) - Git isn't designed for these.

### "Do I really need to use branches for small projects?"

**Answer:** Yes, for practice! Even solo:
- Keeps you in good habits
- Lets you experiment safely
- Makes your GitHub look professional
- Prepares you for team work

### "What if my teammate and I both create a branch with the same name?"

**Answer:** Fine! Branch names are local. On GitHub, if you both push branches with the same name, the second push will be rejected. Solution: coordinate branch names or use prefixes (alice/feature-name, bob/feature-name).

### "How do I know if my code is good enough to open a PR?"

**Answer:** PRs aren't about perfection! Open a PR when:
- Your feature works (compiles, runs)
- You've tested it
- You want feedback

Reviewers will help you improve. That's the point!



---

## 📋 Quick Command Reference Card

**Save this for quick reference:**

```bash
# === REMOTES ===
git clone <url>                    # Copy repo first time
git remote -v                      # Show remotes
git push origin <branch>           # Upload commits
git pull origin <branch>           # Download commits

# === BRANCHES ===
git branch                         # List branches
git checkout -b <name>             # Create + switch
git checkout <name>                # Switch branch
git merge <branch>                 # Merge into current
git branch -d <name>               # Delete branch

# === WORKFLOW ===
# Daily team workflow:
git pull origin main               # Start with latest
git checkout -b feature/my-work    # Create branch
# ... work and commit ...
git push origin feature/my-work    # Push branch
# Open PR on GitHub
# After merge:
git checkout main
git pull origin main               # Get merged work

# === CONFLICTS ===
# When merge conflicts occur:
# 1. Open file, find <<<<<<< markers
# 2. Edit to resolve
# 3. Remove all markers
# 4. git add <file>
# 5. git commit

# === HELP ===
git status                         # Your best friend!
git log --oneline --graph          # Visual history
git diff                           # See changes
```

**Pro tip:** Use `git status` constantly. It tells you what to do next!

---

**End of Advanced Git & GitHub Notebook**
