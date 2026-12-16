---
title: 【Git】版本控制——Git的使用
tags:
  - Git
categories:
  - Git
thumbnail: "https://cdn.jsdelivr.net/gh/dengxuduo408-commits/image-bed@main/img/20261122194046397.png"
date: 2026-11-22 19:36:14
---
### 1、Git介绍
- Git的使用是为了解决*版本控制*的难题。
- 当一个仓库被Git管理起来后，它就变成一个Git仓库，文件夹里会自动生成一个.git的子文件夹，用于存放git版本控制信息。
- Git使用commit作为版本控制基本单元 
```mermaid
  graph LR
    commit#1-->commit#2
    commit#2-->commit#3
```
- Git的仓库分为local repository（电脑本地） & remote repository（Github）

### 2、Git操作介绍
1. Git init：把一个文件夹进行git init即把这个文件夹用 git 管理起来，使其变成Git仓库。
在vscode里：
  1. 打开目标文件夹后，点击source control（源代码管理）
  2. 点击initialize repository(初始化仓库)
- 此时该文件夹就是一个Git仓库。

2. 在仓库根目录创建.gitignore文件
这个文件里存放不想让Git管理的一些文件，有助于让项目开发起来更容易。
```.gitignore
  1、文件名
  2、目录/（整个目录下的所有文件） #比如_pycache_/
```

3. commit
在source control里:
1、change（更改）板块显示改动后的文件，可对这些文件进行stage changes（暂存改动）等操作。
2、commit前填写message，这是对本次修改的备注说明，便于之后管理。
3、点击commit。commit操作实际是将暂存区的文件进行commit，如果没有暂存任何文件，则默认commit所有修改过的文件。

4. Graph区域
1、在Graph（图标）区域看所有commit历史记录。可以点进commit里具体的文件，能看到代表增（+）删（-）的绿、红代码块。
2、鼠标放在每一次commit上，能看到它在仓库里唯一的"ID"--Hash值。右键某一次commit，就能复制其Hash值。

5. 远程提交到Github
1、commit结束后，点击Publish Branch，即提交到Github上（需要事先配置自己的Github账号）。

2、提交完成后在Graph区域能看见两个颜色块，分别为：
![main与origin/main](https://cdn.jsdelivr.net/gh/dengxuduo408-commits/image-bed@main/img/20261202214948193.png)
- 本地仓库的分支叫做“main”
- “origin”是remote name，可以理解为本地Git仓库对Github远程仓库的一个备注。因为一个本地Git仓库可以**同时关联多个远程仓库**（比如同时推Github、Gitee、公司内网仓库等），有了备注就可以区分。而这个remote name备注本质上是对远程仓库的URL起的名字，便于命令行推送：
```
git push origin main #没有origin这个备注的话，就只能把URL一长串老老实实写在代码里：git push https://xxx/xxx/xxx.git main 非常繁琐。
```

origin/main指的就是Github远程仓库上的main分支。

Q:为什么要区别两个仓库呢？它们之间会有区别吗？
A:是的，两个颜色块代表项目所处的位置：“main”表示在本地，项目处于哪一阶段的commit；而“origin/main”表示在远端仓库，项目又处于哪一阶段的commit。

- 当两个颜色块位于同一commit处时，代表此时本地与远端仓库的项目进度一致。
![本地与Github上一致](https://cdn.jsdelivr.net/gh/dengxuduo408-commits/image-bed@main/img/20261202215711493.png)
- 而当二者位于不同commit处时，则代表本地与远端进度不一致（远端的未及时更新）。
![进度不一致](https://cdn.jsdelivr.net/gh/dengxuduo408-commits/image-bed@main/img/20261202220032370.png)

3、commit完成后，为了使远端仓库与本地进度一致，就要“push”（同步更改）

- 上传到Github后，可以修改Github上此项目（仓库）的名字，不一定要和本地的文件夹名字一样：在仓库的settings里面修改仓库名。
- 也可以在Github上先创建新仓库，再在vscode上git init时选择那个远端仓库：
1、前面相同操作commit之后，不要立刻点击publish branch。
2、在source control右边的“···”里，点击remote，点击添加远程存储库，选择目标仓库
3、取一个remote name，一般第一个远程仓库建议命名为“origin”。
4、好了之后再publish branch同步即可。




