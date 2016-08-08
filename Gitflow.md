# Git Flow

## 历史分支
Gitflow使用两个分支记录历史信息```master```分支用于代码发布和记录```tag```. ```develop```分支用于功能的开始和结束以及创建```release```分支

![历史分支图](https://www.atlassian.com/git/images/tutorials/collaborating/comparing-workflows/gitflow-workflow/02.svg)

## 功能分支
功能分支用于新功能的开发. 所有的功能起始于```develop```结束于```develop```. 功能分支完成以后合并到```develop```同时立即删除该分支. 功能分支之间不能相互合并,功能完成之前不能合并到其它分支也不能合并其它分支代码
![功能分支图](https://www.atlassian.com/git/images/tutorials/collaborating/comparing-workflows/gitflow-workflow/03.svg)

```
# start feature
git checkout -b feature-1 develop
git push --set-upstream origin feature-1
# do some changes
git add file-name
git commit
git push
...
# end feature
git checkout develop
git merge feature-1
```

## 功能发布
当一个或多个功能开发完成并且对应```feature```分支已经合并到了```develop```. 基于develop分支创建对应```release```,例如```release-0.1.0```在该分支上做测试修改,确认```release```分支可以部署以后把该分支合并回```master```和```develop```
![功能发布图](https://www.atlassian.com/git/images/tutorials/collaborating/comparing-workflows/gitflow-workflow/04.svg)

#### 创建```release```分支
```
git checkout -b release-0.1 develop
```
#### 修改测试
```
# do some changes
git add file-name
git commit
git push
...
```
#### 完成```release```
```
git checkout master
git merge release-0.1
git push
git checkout develop
git merge release-0.1
git push
git branch -d release-0.1
```

#### 创建TAG
```
git tag -a 0.1 -m "Initial public release" master
git push --tags
```
至此完成```feature```的```release```工作

## 系统维护和bug修复
新开发的功能部署以后进入下一个```release```的开发，遇到需要紧急发布的功能或者线上bug使用```hotfix```和```bugfix```来进行开发部署. ```hotfix```和```bugfix```分支从```master```开始,开发完成以后合并回```master```并且更新到develop
![Hotfix](https://www.atlassian.com/git/images/tutorials/collaborating/comparing-workflows/gitflow-workflow/05.svg)

```
git checkout -b issue-#001 master
# Fix the bug
git checkout master
git merge issue-#001
git push
git checkout develop
git merge issue-#001
git push
git branch -d issue-#001
```

## 测试
> 待讨论

```testing```分支用于测试环境的部署









