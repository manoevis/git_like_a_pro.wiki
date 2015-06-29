_[Home](https://github.com/manoevis/git_like_a_pro/wiki) | Git-logs_

***

**Resources**

* [pretty=format](https://github.com/manoevis/git_like_a_pro/wiki/pretty-format) options

Basics:

```bash
git log --stat
```

```bash
git log --pretty=[oneline|short|full|fuller]
```

```bash
git log --pretty=format:"%h - %an, %ar : %s"
```

ASCII graph:
```bash
git log --pretty=format:"%h %ar - %s" --graph
```

Limiting Log output:
```bash
git log --since=1.month
```