### 检查本地代码状态
From https://github.com/anyboo/yongxing
 + 28b790e...6d73562 master     -> origin/master  (forced update)

Already up-to-date.

### 增加新的代码仓库路径
$ git remote add camelbak https://github.com/HYCTech/CamelBak.git   
$ git remote -v  
camelbak        https://github.com/HYCTech/CamelBak.git (fetch)  
camelbak        https://github.com/HYCTech/CamelBak.git (push)

### 忽略历史记录拉取新仓库代码
$ git pull camelbak master --allow-unrelated-historie  
From https://github.com/HYCTech/CamelBak  
 * branch            master     -> FETCH_HEAD   
Auto-merging README.md  
CONFLICT (add/add): Merge conflict in README.md  
Automatic merge failed; fix conflicts and then commit the result.  

### 使用-f参数强行推送到新仓库
git push camelbak master -f

完成！