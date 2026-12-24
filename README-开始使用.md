# 个人博客：开始使用

这是一套基于 mdBook + GitHub Pages 的个人博客初始模板。页面采用简洁、目录式布局，文章使用 Markdown 编写。

## 你需要准备

1. 一个 GitHub 账号。
2. 将本文件夹中的全部内容上传到一个**公开**仓库。
3. 仓库名称建议使用 `你的GitHub用户名.github.io`（这样网址最短）。

## 发布步骤

1. 登录 GitHub，创建新仓库。若希望网址为 `用户名.github.io`，仓库名必须完全使用 `用户名.github.io`。
2. 选择 Public。GitHub Free 的 Pages 个人网站需要公开仓库。
3. 把本文件夹内的所有文件和隐藏文件夹 `.github` 一并上传到仓库根目录。
4. 打开仓库的 **Settings → Pages**。
5. 在 **Build and deployment → Source** 中选择 **GitHub Actions**。
6. 打开 **Actions** 标签，等待 `Deploy mdBook to GitHub Pages` 工作流运行成功。
7. 稍等片刻，访问 `https://你的GitHub用户名.github.io/`。

## 如何更新文章

- 修改个人介绍：编辑 `src/about.md`。
- 新增随笔：在 `src/posts/` 中新增 `.md` 文件。
- 新增栏目页面：在 `src/` 中新增 `.md` 文件，并在 `src/SUMMARY.md` 添加目录链接。
- 每次把修改提交到 GitHub 的 `main` 分支，网站会自动重新发布。

Markdown 很简单：`#` 是一级标题，`##` 是二级标题，`**文字**` 是加粗，`[文字](网址)` 是链接。

## 重要提醒

GitHub Pages 网站是公开可访问的。不要上传身份证件、手机号、住址、私人聊天记录、未获授权的他人照片或组织内部资料。公开仓库也意味着源文件可被他人查看。

## 官方说明

- GitHub Pages 创建网站：https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site
- GitHub Pages 自动部署：https://docs.github.com/en/get-started/start-your-journey/deploying-your-website-automatically
- mdBook 文档：https://rust-lang.github.io/mdBook/
