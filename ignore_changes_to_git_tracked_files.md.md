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