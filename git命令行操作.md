# 创建分支、并推送到远程
1. $ git branch <branch-name>
1. $ git push --set-upstream origin <branch-name>

# 合并分支
1. 切换到目标分支
    * $ git checkout <dest-branch>
1. 合并源分支到目标分支
    * $ git merge --no-ff <source-branch>
1. 推送到远程
    * $ git push

# 打Tag
1. 切换到要打tag的分支
    * $ git checkout <branch-name>
1. 打tag
    * $ git tag -a <tag-name> -m "说明信息"
1. 推送到远程
    * $ git push origin <tag-name>

# 删除远程分支
$ git push origin --delete tag <tag-name> 或者 $ git push origin :refs/tags/<tag-name>

# 显示分支关系图
$ git log --graph --decorate --oneline --simplify-by-decoration --all

# 删除本地分支
$ git branch -d <branch-name>

# 删除远程分支
1. $ git branch -r -d origin/<branch-name>
1. $ git push origin --delete <branch-name> 或者 $ git push origin :<branch-name>