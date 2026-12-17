# 我的技术文档

欢迎访问我的个人文档网站。本网站使用 MkDocs 构建，通过 GitHub Actions 自动部署到 GitHub Pages。

- 作者：macy1124
- 实践主题：静态文档自动部署
- [关于本项目](about.md)
- [使用指南](guide.md)
- [API 参考](api.md)

## 这个网站解决什么问题

写文档最麻烦的不是写，而是「写完还要手动发布」。传统做法要本地构建、再手工上传生成结果，步骤多、容易漏。

本站把这条链路交给 GitHub Actions：只要把 Markdown 推送到 `main`，工作流自动安装依赖、构建 `site/`、上传产物并发布到 Pages。整个过程不需要本地保留任何构建结果。

## 网站组成一览

| 目录 / 文件 | 作用 |
| --- | --- |
| `docs/` | 网站的所有页面源文件（Markdown） |
| `mkdocs.yml` | 站点名称、主题、导航结构 |
| `.github/workflows/deploy.yml` | 自动构建与部署的工作流 |
| `site/` | 构建产物，由工具生成，不提交仓库 |
| `report/` | 本次实践的过程记录与截图 |

## 一次推送发生了什么

```text
编辑 docs/*.md  →  git push main  →  Actions 触发
      →  安装依赖  →  mkdocs build --strict  →  上传 site/
      →  deploy-pages 发布  →  网站更新
```

自动部署验证：这是我第二次推送后更新的内容。
