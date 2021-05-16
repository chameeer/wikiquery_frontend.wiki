这里是 WikiQuery-backend 的 wiki 页面！

### **写代码之前**

- 无论你现在在哪个分支，先切换到 `master` 分支。 
```
git checkout master
```

- 确保你的本地代码是最新的 ```git fetch origin` 然后 ```git rebase origin/master``` （ **注意** 目前我们不使用 fork，故而 origin 就是本代码仓库，将来或许会采用 fork 开发的方式，则需要 ```git fetch upstream```）
- 检出一个新的分支，分支名应该与你准备开发的内容有关，如 ```git checkout -b update-readme-contributing``` （**注意** 因为不使用 fork，这个名字需要是独一无二的，因此请尽量准确描述你工作的内容，并且在分支被合并后及时删除分支）
- 在新的分支进行开发，并 `commit` 代码，`commit` 之前须 `git status` 确保不会提交不相关的文件

### **提交代码之前**

- 由于你开发期间 `master` 可能有过更新，所以请再确保 `git` 历史是最新的
    - 更新仓库 ```git fetch origin```
    - 载入 `master` 的更新 ```git rebase origin/master```
        - 如果代码可以无法 `fast-forward`，说明你修改过的代码在你开发期间被其他人修改过，你需要手动解决冲突
        - 对于每一个有冲突的代码文件，删除冲突提示，并修改代码，然后 ```git add path/to/conflict/file```
        - 都解决完后继续 rebase ```git rebase --continue```

- 上传你的分支 ```git push --set-upstream origin name-of-your-branch```
- 到本页面手动发起 pull request，并描述清楚你的改动

## 提交代码之后

- 请找相关同学 review 代码
- **绝对不能自己来点击代码合并！绝对不能自己来点击代码合并！绝对不能自己来点击代码合并!**