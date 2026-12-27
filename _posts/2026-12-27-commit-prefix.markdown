---
title:  "Commit prefix"
description: Prefix your commits with a ticket reference based on branch name
date:   2026-12-27 11:00:00 +0200
categories: git
tags: git
---
If you work with a ticket tracking system, it is a good idea to prefix your commits with the ticket reference to add more context to each commit.

I start by creating a feature branch prefixed with the ticket name like so: "ABC-123-my-branch-description". Whenever I commit I have a [git hook](https://git-scm.com/book/en/v2/Customizing-Git-Git-Hooks) in `.git_hooks/prepare-commit-msg` as follows:

```bash
#!/bin/sh
branch_name=$(git rev-parse --abbrev-ref HEAD)

# Interactive commit (skip merges and rebases)
if [ -z "$branch_name" ] || [ "$branch_name" = "HEAD" ]; then
    exit 0
fi

ticket_number=$(echo "$branch_name" | grep -oE '[A-Z]+-[0-9]+')

# Prepend ticket number to the commit message unless already present
if ! grep -q "^$ticket_number" "$1"; then
    echo "$ticket_number: $(cat "$1")" > "$1"
fi
```

This hook takes the ticket from the branch name and prepends it to the commit message so I don't have to do it manually.
