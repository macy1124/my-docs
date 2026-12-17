# my-docs

个人技术文档网站，使用 MkDocs Material 编写，通过 GitHub Actions 自动部署到 GitHub Pages。

- 网站地址：https://macy1124.github.io/my-docs/
- 实验报告：[个人实验报告](report/README.md)
- 源码目录：`docs/`（四页：首页、关于、使用指南、API 参考）

## 本地预览

```bash
python -m venv .venv
.\.venv\Scripts\Activate.ps1        # macOS/Linux: source .venv/bin/activate
python -m pip install -r requirements.txt
python -m mkdocs serve
```

默认地址 http://127.0.0.1:8000/ 。

## 构建

```bash
python -m mkdocs build --strict
```

## 目录结构

```text
.
├── .github/workflows/deploy.yml   # 自动构建与部署
├── docs/                          # 网站页面源文件
├── mkdocs.yml                     # 站点配置
├── requirements.txt               # 构建依赖
└── report/                        # 实践过程记录与截图
```
