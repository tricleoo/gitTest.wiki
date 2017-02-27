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

6、stash

一、添加改动到stash。在原分支 git stash save -a "messeag"，网上很多很多资料都没有加 -a 这个option选项，我想他们的代码开发可能都是在原代码上进行修改吧。而对于在项目里加入了代码新文件的开发来说，-a选项才会将新加入的代码文件同时放入暂存区。

二、恢复改动。如果你要恢复的是最近的一次改动，git stash pop即可，我用这个用的最多。如果有多次stash操作，那就通过git stash list查看stash列表，从中选择你想要pop的stash，运行命令git stash pop stash@{id}或者 git stash apply stash@{id}即可。这方面网上的资料挺多的。

三、删除stash。git stash drop <stash@{id}>  如果不加stash编号，默认的就是删除最新的，也就是编号为0的那个，加编号就是删除指定编号的stash。git  stash clear 是清除所有stash,整个世界一下子清净了！

四、git stash pop  与 git stash apply <stash@{id}> 的区别。

当我使用git stash pop 和 git stash apply 几次以后，我发现stash  list 好像比我预计的多了几个stash。于是我便上网去了解了一下这两个命令的区别。原来git stash pop stash@{id}命令会在执行后将对应的stash id 从stash list里删除，而 git stash apply stash@{id} 命令则会继续保存stash id。对于有点强迫症的我来说，是容不下越来越多的陈旧stash id 仍然存在的，所以我更习惯于用git stash pop 命令。