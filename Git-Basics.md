_[Home](https://github.com/manoevis/git_like_a_pro/wiki) | Git Basics_

***

Initializing a repo in an existing dir:

```bash
git init
```

stage a file or dir you want to track:

```bash
git add *.c lib/
```

commit staged files:

```bash
git commit -m "initial commit"
```

clone a repo:

```bash
git clone some.url/any/format/like/ssh
```

check status of files

```bash
git status
```
short version of output:
```bash
git status -s
```

viewing unstaged changes (put a file name after for an individual file diff):
```bash
git diff
```

viewing stages changes:
```bash
git diff --stage
```

most important! viewing manuals:
```bash
git help <command>
```

moving files:
```bash
git mv file_from file_to
```

removing files:
```bash
git rm filename
```