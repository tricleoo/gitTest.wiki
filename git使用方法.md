1、使用 git remote prune origin 命令,删除了那些远程仓库不存在的分支。
http://blog.csdn.net/qq_16885135/article/details/52777871

2、删除远程无用的分支
git push origin :branchName
注意origin后面的空格

3、本地分支传到远程分支
git push origin localBranchName:remoteBranchName

4、拉取远程代码到本地
git pull origin remoteBranchName:localBranchName

5、解决已提交request的冲突

Administrator@android-cef363fbd34g5n38 MINGW64 /d/PycharmProjects/gitTest (b2)
$ git checkout master

Administrator@android-cef363fbd34g5n38 MINGW64 /d/PycharmProjects/gitTest (master)
$ git pull

Administrator@android-cef363fbd34g5n38 MINGW64 /d/PycharmProjects/gitTest (master)
$ git checkout b2

Administrator@android-cef363fbd34g5n38 MINGW64 /d/PycharmProjects/gitTest (b2)
$ git rebase master
提示有冲突

Administrator@android-cef363fbd34g5n38 MINGW64 /d/PycharmProjects/gitTest (b2|REBASE 1/1)
$ git add mergeTest.py

Administrator@android-cef363fbd34g5n38 MINGW64 /d/PycharmProjects/gitTest (b2|REBASE 1/1)
$ git rebase --continue
Applying: dljf

Administrator@android-cef363fbd34g5n38 MINGW64 /d/PycharmProjects/gitTest (b2)
$ git status
提示与远程的b2不同，使用pull拉取并合并代码
  (use "git pull" to merge the remote branch into yours)

Administrator@android-cef363fbd34g5n38 MINGW64 /d/PycharmProjects/gitTest (b2)
$ git pull

Administrator@android-cef363fbd34g5n38 MINGW64 /d/PycharmProjects/gitTest (b2|MERGING)
$ git status

Administrator@android-cef363fbd34g5n38 MINGW64 /d/PycharmProjects/gitTest (b2|MERGING)
$ git add mergeTest.py

Administrator@android-cef363fbd34g5n38 MINGW64 /d/PycharmProjects/gitTest (b2|MERGING)
$ git commit
完成解决冲突
[b2 3705a1e] Merge branch 'b2' of https://github.com/tricle0/gitTest into b2

Administrator@android-cef363fbd34g5n38 MINGW64 /d/PycharmProjects/gitTest (b2)
$ git status
On branch b2
Your branch is ahead of 'origin/b2' by 5 commits.
  (use "git push" to publish your local commits)
Untracked files:
  (use "git add <file>..." to include in what will be committed)

        .idea/

nothing added to commit but untracked files present (use "git add" to track)

Administrator@android-cef363fbd34g5n38 MINGW64 /d/PycharmProjects/gitTest (b2)
$ git push
Counting objects: 6, done.
Delta compression using up to 8 threads.
Compressing objects: 100% (4/4), done.
Writing objects: 100% (6/6), 568 bytes | 0 bytes/s, done.
Total 6 (delta 2), reused 0 (delta 0)
remote: Resolving deltas: 100% (2/2), completed with 1 local objects.
To https://github.com/tricle0/gitTest.git
   13958da..3705a1e  b2 -> b2

