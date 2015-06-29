_[Home](https://github.com/manoevis/git_like_a_pro/wiki) | [Git-logs](https://github.com/manoevis/git_like_a_pro/wiki/Git-logs) | pretty=format_

***

```bash
git log --stat
```

```bash
git log --pretty=[oneline|short|full|fuller]
```

```bash
git log --pretty=format:"%h - %an, %ar : %s"
```

Options for `git log --pretty=format`:

Option | Description of Output
------ | ---------------------
%H | Commit hash
%h | Abbreviated commit hash
%T | Tree hash
%t | Abbreviated tree hash
%P | Parent hash
%p | Abbreviated parent hash
%an | Author name
%ae | Author e-mail
%ad | Author date (format respects the –date= option
%ar | Author date, relative
%cn | Committer name
%ce | Committer e-mail
%cd | Committer date
%cr | Committer date, relative
%s | Subject
