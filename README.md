# 个人学术主页（基于 al-folio）

## 上线

1. 在 GitHub 新建一个**空的公开仓库**，名字必须是 `你的用户名.github.io`。
2. 仓库 **Settings → Actions → General → Workflow permissions**，选 **Read and write permissions**，保存。
3. 把 `_config.yml` 里的 `your-username` 换成你的用户名，`baseurl:` 保持留空，不要删。
4. 在本文件夹里运行（或用 GitHub Desktop 推送）：

   ```bash
   git init -b main
   git add .
   git commit -m "Initial site"
   git remote add origin https://github.com/你的用户名/你的用户名.github.io.git
   git push -u origin main
   ```

   不要用网页拖拽上传，容易漏掉隐藏的 `.github` 文件夹，网站就不会自动构建。

5. 打开 **Actions**，等 **Deploy site** 变绿。
6. **Settings → Pages**，Source 选 **Deploy from a branch**，分支选 **gh-pages**（不是 main）。

以后每次推送到 main 都会自动更新网站。

## 填内容

| 内容 | 文件 |
| --- | --- |
| 姓名、网址 | `_config.yml`（`first_name`、`last_name`、`url`，以及 `scholar:` 下的姓名，用来在论文列表里标出你） |
| 首页简介 | `_pages/about.md` |
| 照片 | 替换 `assets/img/prof_pic.jpg` |
| 邮箱、GitHub、Scholar 图标 | `_data/socials.yml` |
| 论文 | `_bibliography/papers.bib`，加 `selected = {true}` 会显示在首页 |
| 项目 | `_projects/`，每个项目一个 `.md`，`category` 决定归在哪一栏 |
| 项目分栏 | `_pages/projects.md` 的 `display_categories`，改成你的研究方向 |
| CV | `_data/cv.yml`，网页自动更新，PDF 由 GitHub 自动生成 |
| 动态 | `_news/` |
| 博客 | `_posts/年-月-日-标题.md` |

还没有论文时，把 `_pages/publications.md` 的 `nav` 改成 `false`，并把 `_pages/about.md` 的 `selected_papers` 改成 `false`。

## 发布 notebook

1. 先在本地运行好并保存，网站显示的是已保存的输出，不会重新运行。
2. 放进 `assets/jupyter/`。
3. 把 `docs/templates/notebook-post.md` 复制成 `_posts/年-月-日-标题.md`，把里面两处 `ridge.ipynb` 换成你的文件名，标题和日期也要改。
4. 第一次发博客时，把 `_pages/blog.md` 的 `nav` 改成 `true`。

## 公开前检查

下面的命令没有任何输出，就说明示例内容都换完了：

```bash
grep -rnE "EXAMPLE|YOUR_|your-username|you@example.com|example\.com|City, Country" _config.yml _pages _data _projects _posts _news _bibliography
```

更多设置见 `docs/CUSTOMIZE.md`。主题采用 MIT 许可，见 `LICENSE`。
