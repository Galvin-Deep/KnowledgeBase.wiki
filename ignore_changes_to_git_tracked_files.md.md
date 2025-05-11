# 需求
一个已经在远程仓库的文件，修改以后，提交时会被忽略。

# how to

```bash
git update-index --assume-unchanged <file>
git update-index --no-assume-unchanged <file>
```

# 深入
从 git clone 的项目文件，往往其配置文件是需要修改以后才能在本地运行的。提交代码时，要注意不要提交配置文件，这很麻烦，一不留神提交了，就更麻烦了。

`git update-index --assume-unchanged` 多数时候都是 ok 的，但是有时候切换分支时也会遇到提示

```bash
git checkout branch-name
error: Your local changes to the following files would be overwritten by checkout:
        xxx/xxx.properties
Please commit your changes or stash them before you switch branches.
Aborting
```

Why?

经研究发现，是这个文件的原始版本和另一个分支冲突了。

比如有分支 branch_a 和 branch_b，如果它们的 xxx.properties 本身就不一致，那即使你使用上述命令忽略了修改，也是无法切换的。

# 关于 --assume-unchanged
实际上这个指令并不影响 checkout，它只对如下命令起作用

- git status	不会显示该文件已修改
- git diff	不会显示该文件有改动
- git commit	如果你强行 `git commit -a`，该文件不会被包含，因为 Git 不认为它变了

那么 checkout 时，到底发生了什么，导致失败呢？

因为对文件应用了 `--assume-unchanged`，那么这个文件就不会 commit，对于未 commit 的文件，git 会从本地数据库取出其原始版本，与目标分支上的文件进行对比

- 文件一致：允许切换，这样可以带着未 commit 的文件切换到新分支
- 文件不一致：不允许切换，`--assume-unchanged` 指令不会在这种情况起任何作用

所以，要想切换分支，需要满足如下条件之一
- 所有文件都 commit 了
- 未 commit 的文件，其原始版本和目标分支一致