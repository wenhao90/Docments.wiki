### 克隆提交流程

1.初始化本地仓库：
>git init

2.克隆Github repository到本地:
>git clone git@github.com:wenhao90/idea.git

3.查看文件状态：
>git status

4.查看文件修改内容：
>git diff readme.txt

5.命令可将该文件添加到暂存区(Index)：
>git add *|filename

6.暂存区内容添加到Head中：
>git commit (-m '修改或新增原因')|-a

7.确保你的本地git工作目录下已经增加了远程分支了：
>git remote -v

8.推送远程分支：
>git push origin master

9.查看提交记录：
>git log remotes/origin/master

10.更新你的本地仓库至最新改动
>git pull

***

###工作区操作

1.取消已缓存的内容
>git reset HEAD

2.将文件从缓存区和你的工作目录删除。
>git rm file

3.在工作目录中留着该文件
>git rm --cached README 

4.重命名磁盘上的文件
>git mv README  README.md

5.删除文件和目录
>git clean -xdf

***

###分支操作

1.创建分支命令：
>git branch (branchname)

2.切换分支命令:
>git checkout (branchname)

3.合并分支命令:
>git merge

4.列出分支基本命令：
>git branch

5.删除分支命令：
>git branch -d (branchname)

6.合并冲突
>cat test.txt

***

###其他操作

1.Git 标签
>git tag -a v1.0 

2.添加一个新的远程仓库,如果从远程clone的不需要
>git remote add [shortname] [url]

3.git安装
生成ssh key；
>ssh-keygen -t rsa -C "your_email@youremail.com"
