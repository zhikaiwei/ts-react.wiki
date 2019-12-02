
一：使用git修改（推荐）

文件名修改：

git mv A.js a.js

文件夹名修改：先把文件夹名修改为其他名称，再修改指定文件夹名。

git mv A B
git mv B a
二：设置git大小写敏感（不推荐）。多分支切换报错。
git config core.ignorecase false
三：先将文件名修改其他名称，推送到远程后，再修改指定文件名。 多分支切换有可能出现错误。