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
#若全部
git config --global user.name "你的名字"
git config --global user.email "你的邮箱"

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
```bash
cat > .gitignore <<'EOF'
.venv/
.ros_log/
__pycache__/
*.pyc
build/
install/
log/
.vscode/
EOF
```


## git 和github 的关系
###
产生联系
```bash
git remote add origin https://github.com/hezj07/RM.git
git remote -v
git push -u origin main #-u会记住本地mian对应远程main
```

可以使用https或者ssh
```bash
git remote set-url origin git@github.com:hezj07/RM.git

```

```bash
git clone 地址 #克隆仓库
git remote -v #查看配置的远程仓库address
git fetch #刷新分支
git pull  #整合分支
git push  #提交远程仓库
```

## SSH
### 步骤
1. 在本电脑没有生成过github-ssh,所以执行
```bash
#生产
ssh-keygen -t ed25519 -C "hzj070707@qq.com"

#启动密钥代理，加载私钥
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519

```
2. 将本地产生的公共密钥在github配置
```bash
cat ~/.ssh/id_ed25519.pub
#复制后，在gihub配置
```

3. 测试与尝试提交，若没有在github仓库需要先建立

```bash
ssh -T git@github.com #测试连通

cd ~/RM
git init -b main #初始化

git remote add origin git@github.com:hezj07/RM.git #添加github地址

git push -u origin main
#追踪分支关系


#以后修改
git status
git diff
git add 要提交的文件
git commit -m "说明这次修改"
git push
```
4. 一些修正
```bash
#删除一个错误文件
cd ~/RM
git rm 错误文件名
git commit -m "删除错误文件"
git push
#删除一整个目录
git rm -r 目录名
git commit -m "删除错误目录"
git push
#git rm --cached 文件名
git rm --cached file _name
echo "文件名" >> .gitignore
git add .gitignore
git commit -m "停止跟踪本地文件"
git push
```