# Upload Guide

Use these commands after creating a new GitHub repository.

## New Repository

```bash
git init
git add .
git commit -m "Initial commit: add A to Z Resources for Researchers"
git branch -M main
git remote add origin https://github.com/atikuzzaman524/A-to-Z-Resources-for-Researchers.git
git push -u origin main
```

## Existing Repository With Files

```bash
git pull origin main --rebase
git push -u origin main
```

If Git shows unrelated histories:

```bash
git pull origin main --allow-unrelated-histories
git push -u origin main
```

## Suggested GitHub Description

```text
A professional curated list of A-to-Z resources for researchers, PhD students, academics, and research teams.
```

## Suggested GitHub Topics

```text
research, researcher-resources, phd, academic-writing, literature-review, open-science, reproducibility, data-analysis, systematic-review, grants, academic-career, awesome-list
```
