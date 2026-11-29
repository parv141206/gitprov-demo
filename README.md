# Git + GitHub 101: Fill in the Blanks

Welcome! This repo is full of stories with blanks (`____`).
Your job: replace blanks with the most **unexpected, absurd, wholesome-but-unhinged** thing you can think of.
The tech team merges the funniest pull requests live. **Every merged PR = 1 point.** Top 3 win.

## How to play

1. **Fork** this repo (top-right "Fork" button).
2. **Clone** your fork:
   ```bash
   git clone https://github.com/<your-username>/<this-repo>.git
   cd <this-repo>
   ```
3. **Create a branch**:
   ```bash
   git checkout -b my-funny-lines
   ```
4. **Edit** any file in `stories/`. Replace one or more `____` with your line.
   Keep each sentence on its own line, and don't delete other lines.
5. **Stage and commit**:
   ```bash
   git add stories/
   git commit -m "Fill in the hackathon story"
   ```
6. **Push** to your fork:
   ```bash
   git push origin my-funny-lines
   ```
7. **Open a Pull Request** on GitHub from your branch into this repo's `main`.

Want more points? Make more PRs! Start each new one from a fresh branch:
```bash
git checkout main
git pull https://github.com/<this-repo-owner>/<this-repo>.git main
git checkout -b round-two
```

## Rules
- Keep it funny, not mean. No offensive content; organizers will close those PRs.
- Only edit lines that contain `____`.
- Merge conflicts are expected. The organizers will handle them, and that's part of the lesson.
