---
title:  "Git cycles"
description: Common git commands I use
date:   2026-12-27 13:00:00 +0200
categories: git
tags: git
---

## Init

Every git repository starts out with initialization in the project directory:

```bash
git init
```

## Remote

Once initialized you probably want to hook it up to a remote:

```bash
git remote add origin git@example.com:you/project.git
git push -u origin master
```

## Work

We can now do some work. Start by creating a topic branch from the updated master:

```bash
git switch master
git pull
git switch -c ABC-123-description
```

Where `ABC-123` is the ticket reference from your issue trackng system. Use a nice description for your branch.

Do some work and commit with:

```bash
git add .
git commit -m "Message"
```

I like to commit using `git gui`, or better yet using [Magit](https://magit.vc/) but that's another discussion.

When you are done committing publish your branch and get it reviewed and approved:

```bash
git push -u origin ABC-123-description
```

If you have feedback commit some more and `git push` again.

## Merge

When it's approved, merge it with:

```bash
git switch master
git pull
git merge ABC-123-description
git push
```

If you have conflicts resolve them and:

```bash
git merge --continue
```

And then push your most recent master:

```bash
git push
```

## Release

To make a release, tag with:

```bash
git tag -a v1.0.0 -m "Description"
git push --tags
```
