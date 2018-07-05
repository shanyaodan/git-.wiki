Git cannot lock ref 'HEAD': unable to resolve reference HEAD

git gc

git fsck --full

git symbolic-ref HEAD refs/heads/master


rm -rf .git


删除有问题的refs，可以直接在.git/refs下面根据错误提示删除对应的refs文件，比如这个就是需要删除

refs/remotes/origin/git/yousa/feature_01文件（嫌麻烦直接删除整个refs目录也行）

使用git命令删除相应refs文件，git update-ref -d refs/remotes/origin/git/yousa/feature_01

简单粗暴强行git pull，执行git pull -p



