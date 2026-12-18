# 构造模拟实验室

[![Deploy](https://github.com/geovbox/geovbox.com/actions/workflows/deploy.yml/badge.svg)](https://github.com/geovbox/geovbox.com/actions/workflows/deploy.yml)

此项目是 [构造模拟实验室](https://geovbox.com) 主页的网站源码。

欢迎来到 [构造模拟实验室](https://geovbox.com/) 的世界，`ZDEM` 和 `VBOX` 是用于构造模拟的二维离散元软件。

本项目开始于2017年，是由 ZDEM、VBOX 开发者 [李长圣](https://geovbox.com/about/lichangsheng/) 维护的 软件官网，2019年初由阿里云迁移到 github pages 。

## 网站编译

### 环境准备

1. **Hugo extended 0.97.3**（必须是 extended 版，且版本与 CI 保持一致，新版 Hugo 与 Wowchemy v5 主题不兼容）
   - 下载：https://github.com/gohugoio/hugo/releases/tag/v0.97.3
   - Windows 选 `hugo_extended_0.97.3_Windows-64bit.zip`，解压后把 `hugo.exe` 所在目录加入 `PATH`
   - 检查：`hugo version` 应输出 `hugo v0.97.3-... extended`
2. **Go**（任意较新版本）：主题以 Hugo Module 形式引用（见 `go.mod`），首次编译时 Hugo 会调用 Go 自动下载主题，需要能访问 GitHub。
3. **Git**

### 本地预览

```bash
git clone https://github.com/geovbox/geovbox.com.git
cd geovbox.com
hugo server        # 或 make server
```

浏览器打开 http://localhost:1313/ （英文版为 http://localhost:1313/en/ ），修改内容后页面会自动刷新。

### 编译静态网站

```bash
hugo               # 或 make build，生成的网站在 public/ 目录
make clean         # 清理 public/、resources/ 等编译产物
```

### 部署

无需手动部署：推送到 `master` 分支后，GitHub Actions（`.github/workflows/deploy.yml`）会自动编译并发布到 `gh-pages` 分支，几分钟后 https://geovbox.com 即更新。提交 PR 时会自动生成预览链接（`.github/workflows/preview-pr.yml`）。

## 相关链接

- 官网：https://geovbox.com/
- 手册：https://doc.geovbox.com/


## 致谢

[gmt-china](https://github.com/gmt-china) 的开源项目 [gmt-chain.org](https://github.com/gmt-china/gmt-china.org)，对本网站的编写起到了很大的帮助作用。

