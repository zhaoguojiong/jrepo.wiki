# 创建分支、并推送到远程
1. $ git branch release_2.1.0
1. $ git push --set-upstream origin release_2.1.0

# 合并分支
1. 切换到目标分支
    * $ git checkout master
1. 合并源分支到目标分支
    * $ git merge --no-ff develop
1. 推送到远程
    * $ git push

# 打Tag
1. 切换到要打tag的分支
    * $ git checkout master
1. 打tag
    * $ git tag -a v1.2.0 -m "说明信息"
1. 推送到远程
    * $ git push origin v1.2.0

# 显示分支关系图
$ git log --graph --decorate --oneline --simplify-by-decoration --all

# 删除本地分支
$ git branch -d branch-name

# 删除远程分支
1. $ git branch -r -d origin/branch-name
1. $ git push origin :branch-name