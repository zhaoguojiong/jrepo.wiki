# 创建分支、并推送到远程
1. $ git branch branchName
1. $ git push --set-upstream origin branchName

# 合并分支
1. 切换到目标分支
    * $ git checkout destBranch
1. 合并源分支到目标分支
    * $ git merge --no-ff sourceBranch
1. 推送到远程
    * $ git push

# 打Tag
1. 切换到要打tag的分支
    * $ git checkout branchName
1. 打tag
    * $ git tag -a tagName -m "说明信息"
1. 推送到远程
    * $ git push origin tagName

# 删除远程分支
$ git push origin --delete tag tagName 或者 $ git push origin :refs/tags/tagName

# 显示分支关系图
$ git log --graph --decorate --oneline --simplify-by-decoration --all

# 删除本地分支
$ git branch -d branchName

# 删除远程分支
1. $ git branch -r -d origin/branchName
1. $ git push origin --delete branchName 或者 $ git push origin :branchName