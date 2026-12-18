# CLAUDE.md — geovbox.com

构造模拟实验室 / ZDEM（VBOX）二维离散元软件官网 https://geovbox.com 的源码。纯内容型静态站，日常工作几乎都是**新增论文/新闻、更新视频列表、更新用户名单和个人简历**，很少改模板。软件手册是另一个站点 https://doc.geovbox.com （不在本仓库，源码在 GitHub `geovbox/zdem_doc`，Sphinx 构建，推送 master 即自动部署）。

## 技术栈

- **Hugo extended 0.97.3**（CI 固定此版本；本机 PATH 中目前没有 `hugo`，需要时自行下载 `hugo_extended_0.97.3_Windows-64bit`）。不要随意升级 Hugo，Wowchemy v5 模块对新版 Hugo 不兼容。
- 主题：Wowchemy v5 Hugo 模块（`go.mod` 锁定 `wowchemy-hugo-modules/wowchemy/v5 v5.0.0-20220423180919-...`），已用 `hugo mod vendor` 放进仓库的 `_vendor/`，构建时直接用它，不需要 Go 和网络。不要手改 `_vendor/` 里的文件，要改主题模板就在根目录 `layouts/` 下放同名文件覆盖（如 `layouts/partials/pagination.html`）；重新运行 `hugo mod vendor` 会覆盖整个 `_vendor/`。
- 部署：GitHub Pages（仓库 `geovbox/geovbox.com`），自定义域名见 `static/CNAME`。

## 构建与预览

```bash
make build     # = hugo，输出到 public/
make server    # = hugo server，本地预览 http://localhost:1313/
make clean     # 删除 public/ resources/ assets/jsconfig.json
```

没有测试套件。"测试"= 本地 `hugo` 构建无报错 + `hugo server` 中目视检查页面（中英文两个版本都看）。
较大改动后可 `hugo --destination <临时目录>` 构建，再扫描生成的 HTML 中所有站内 `href`/`src` 是否指向存在的文件（忽略 `whatsapp://` 分享链接和模板占位 `{{relpermalink}}`）。

## CI（.github/workflows）

- `deploy.yml`：push 到 `master` 即构建并以 `force_orphan` 推送到 `gh-pages` 分支 → **推送 master 就等于上线**。
- `preview-pr.yml`：PR 预览，部署到 `geovbox/sitepreview` 仓库（需要 secret `TOKEN_DOCUMENT_DEPLOY`，fork 的 PR 不生效）。
- `check-links.yml`：每周日用 lychee 检查链接，结果开 Issue。
- 平时作者直接在 `master` 上提交，不走 PR。

## 目录结构

```
config/_default/
  config.yaml      站点配置（baseURL、默认语言 zh、permalinks、cascade）
  params.yaml      Wowchemy 参数（外观、百度统计、页头页脚、搜索）
  menus.yaml       中文导航菜单（锚点 #posts/#video/#docs/#download/#users/#contact）
  languages.yaml   zh / en 定义 + 英文导航菜单（改菜单时两处同步）
content/
  home/            首页各区块（Wowchemy widget），每个都有 .md + .en.md
    hero.md(weight 3) posts.md(10) video.md(20) docs.md download.md users.md(70) contact.md
  blog/            新闻/论文介绍，57 篇左右，按 YYYY-MM-DD-名称 建目录
  about/<拼音名>/  人员页（index.md + 头像图片）；多数人只有头像，被 users.md 引用
layouts/shortcodes/  自定义短代码：row.html、col.html（Bootstrap 栅格）、includecode.html
layouts/partials/pagination.html  覆盖 Wowchemy 同名模板：列表页分页带页码
assets/media/        站点 logo/icon（ZDEM_logo.png、icon.png）
static/              CNAME、公众号二维码
```

`public/`、`resources/`、`.hugo_build.lock` 已在 .gitignore 中（`resources/` 目录存在但不提交）。

## 内容规范

### 新增一篇 blog（最常见的任务）

1. 新建页面包目录 `content/blog/YYYY-MM-DD-<简短名>/`，如 `2025-08-01-paper2025yangwenxiong`、`2026-11-09-paper2026zhengjinhang`。
   - 日期取自目录名（`frontmatter.date: [":filename", ":default"]`），front matter 中的 `date` 也保持一致。
2. 中文 `index.md` + 英文 `index.en.md`（几乎所有旧文都有英文版；新文章也应补齐）。
3. 图片与 md 放同一目录，正文中用相对文件名引用。
4. Front matter 模板（YAML）：

```yaml
---
title: "中文标题（期刊名）"
date: 2026-11-09
categories:
    - 文章          # 常用：文章 / 新闻 / 课程 / 视频 / 会议 / 学位论文 / 报告；英文版用 article 等
tags:
    - 关键词
authors:
    - 作者名
images:
    - Figure1.jpg   # 必须是该目录中真实存在的文件名，作为封面/分享图
slug: 20261109      # 最终 URL 为 /blog/<slug>/；历史上用 YYYYMMDD
---
```

5. 论文介绍类文章的惯用结构：下载原文链接 → 论文引用 → 题目（中英）→ 作者及单位 → 摘要（中文概述 + 英文原文）→ 研究内容 → 代表性图件 → 结论 → 致谢 → 数据与软件 → 参考文献。
6. 插图写法（Hugo 内置 figure + 中文图注 h5 + 英文原图注斜体）：

```markdown
{{< figure src="Figure2.jpg" title="" width="900px" >}}
<h5>Figure 2. 中文图注……</h5>

*Figure 2. English caption...*
```

### 首页与人员

- 首页区块都在 `content/home/`，`widget = "blank"` 的区块（hero/video/users/download 等）正文直接写 Markdown + HTML + `{{% row %}}`/`{{% col "col-md-4" %}}` 短代码；front matter 多为 TOML（`+++`）。
- 新增视频教程：在 `content/home/video.md`（及 `video.en.md`）按已有 `<h3>…</h3><p>…</p><div class="text-left"><a class="btn btn-primary">…` 格式追加，视频托管在 B 站。
- 新增软件用户：编辑 `content/home/users.md`（及 `users.en.md`）中的列表；有个人页时链接到 `/about/<拼音名>/`，头像放 `content/about/<拼音名>/<拼音名>.png`。
- 李长圣简历：`content/about/lichangsheng/index.md` 与 `index.en.md`，经常更新，两个语言版本要同步。

### 通用

- 中英双语：中文是默认语言（无 URL 前缀），英文在 `/en/`。改中文内容时检查对应 `.en.md` 是否也需改（首页 video/users/hero/download/contact 和李长圣简历最容易漏同步）。
- 英文页面中的站内链接要带 `/en/` 前缀（如 `/en/blog/20200521/`、`/en/about/lichangsheng/`）；只有中文页的人员（wuzhenyun、xuwenqiao）才链到 `/about/...`。
- 英文页面不要留中文全角标点（`：，（）、。`）和中文小标题；中文文件名的图片引用照旧保留。
- 示例/图库/超算说明都在手册站：`https://doc.geovbox.com/latest/push/`、`.../latest/struct/exN_xxx/`、`.../latest/gallery/`、`.../latest/hpc/`、图片在 `.../latest/_images/`。本站已没有 `/example/`、`/gallery/`、`/hpc/`、`/download/` 路径。
- 英文站的标题、页脚、SEO 描述、日期格式在 `languages.yaml` 的 `en.params` 中覆盖。注意：`en.params` 下的某个键（如 `marketing`、`footer`、`locale`）会**整块替换** `params.yaml` 中同名块，改 `params.yaml` 这些块时要同步改 `languages.yaml`。
- 新闻/论文中的外部链接优先用 DOI（`https://doi.org/...`）。
- 提交信息简短，中文或英文均可，惯例如 `add <姓名> <年份> paper`、`update lichangsheng cv, users`。

## 注意事项

- 仓库体积大（content 约 176 MB，图片直接入库，未用 LFS）。新增图片前尽量压缩（jpg，宽度 ≤ 2000px），不要提交原始大 PNG/PDF/视频。`.gitattributes` 已把 png/jpg/pdf 标为 binary。
- `images:` 和 `figure src=` 引用的文件名必须与目录中实际文件完全一致（注意空格、大小写、扩展名），否则构建可能告警或图片 404。
- 正文中出现的 `{{< >}}` / `{{% %}}` 是 Hugo 短代码，不要当普通文本改写或转义。
- `config.yaml` 的 `cascade` 和 `permalinks` 会影响全站 URL；改动会导致旧链接失效（`disableAliases: true`，无自动跳转）。
- `static/blog/video-totorial-publish/` 和 `static/en/blog/video-totorial-publish/` 是旧拼写网址的跳转页（指向 `video-tutorial-publish`），保留以免外部旧链接失效。改文章 slug 时可用同样方式加跳转页（`disableAliases: true`，Hugo 不会自动生成）。
- 不要删除 `static/CNAME`（PR 预览流程会在 CI 中临时删除，本地不需要）。
- 百度统计 ID 在 `params.yaml` 的 `marketing.analytics.baidu_tongji`，勿随意改。
- 删除个人照片目录中的 `Thumbs.db` 之类系统文件，不要提交。
