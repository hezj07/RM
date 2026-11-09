# git 学习
目的：管理版本

## 分区
 - 工作区
 - 暂存区
 - 历史版本
 ## 小的练习

 ### 初始化 
  ```bash
  mkdir -p /home/hzj/RM/git-practice
cd /home/hzj/RM/git-practice

git init -b main #-b名字

git config user.name "你的名字"
git config user.email "you@example.com"
```

### 常用指令

```bash 
git status #查看状态
git log #看日至
git add "file_name" #添加至暂存区
git commit -m  "提交说明" #注意是把暂存区的都提交
git diff #查看工作区和上次提交的差异
git diff --staged #暂存与历史版本
git switch -c "new name" #创立新分支
git switch "name" #切换到什么分
```
### gitignore
创建一个.gitignore的文件，里面配置不需要提交的文件


## git 和github 的关系
###

```bash
git clone 地址 #克隆仓库
git remote -v #查看配置的远程仓库address
git fetch #刷新分支
git pull  #整合分支
git push  #提交远程仓库
