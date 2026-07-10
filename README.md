# Wtbam Hexo Blog

这个仓库保存 Hexo 源文件。提交到 GitHub 后，GitHub Actions 会自动编译 `public/` 并发布到 GitHub Pages，不需要再维护另一个 `wtbam.github.io` 本地目录。

## 日常写作

新建文章：

```powershell
pnpm new:post "文章标题"
```

新建独立页面：

```powershell
pnpm new:page "页面名称"
```

本地预览：

```powershell
pnpm server
```

本地构建检查：

```powershell
pnpm deploy
```

发布：

```powershell
git add .
git commit -m "Add new page"
git push
```

## 首次迁移到一个文件夹

1. 在 GitHub 的 `wtbam.github.io` 仓库里，把 Pages 的 Source 设置为 `GitHub Actions`。
2. 把当前 `D:\code\hexo` 作为唯一工作目录初始化并推送到 `wtbam.github.io` 仓库。
3. 以后只在这个目录写文章和推送代码。`public/` 是本地生成结果，已经被 `.gitignore` 忽略。

示例命令：

```powershell
git init
git branch -M master
git remote add origin https://github.com/wtbam/wtbam.github.io.git
git add .
git commit -m "Migrate Hexo source"
git push -u origin master
```

如果远程仓库还保留着旧的纯静态页面历史，首次推送可能提示 non-fast-forward。确认已经切换 Pages Source 为 `GitHub Actions`，并且旧仓库内容不再需要保留后，再用：

```powershell
git push -u origin master --force-with-lease
```
