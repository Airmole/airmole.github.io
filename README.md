# Airmole Blog 

- Hugo

## commands

本地预览

```
hugo server
```

新建文章

```
hugo new posts/文章标题/index.md
# 默认生成路径在content文件夹下
```


带草稿文章预览

```
hugo server --buildDrafts
hugo server -D
```

发布（不含草稿文章）

```
hugo
```

## 总结

日常发布文章

```
hugo new posts/[title]/index.md
hugo server -D
hugo
git status
git add .
git commit -m 'comment'
git push origin
```