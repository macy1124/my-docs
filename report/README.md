# 实践项目2：个人实验报告

## 1. 基本信息

- GitHub 登录名：macy1124
- 个人仓库地址：https://github.com/macy1124/my-docs
- 最终网站地址：https://macy1124.github.io/my-docs/

## 2. 实践过程与关键截图

### 2.1 仓库创建

在 GitHub 上新建公开仓库 `my-docs`，默认分支为 `main`，克隆到本地后在仓库内执行 `git branch --show-current` 确认分支。

![个人仓库首页](images/01-repository.png)

### 2.2 项目结构与 MkDocs 配置

目录按「源文件 / 配置 / 产物 / 报告」分离：

```text
my-docs/
├── .github/workflows/deploy.yml
├── docs/            # index.md、about.md、guide.md、api.md
├── mkdocs.yml       # site_name、theme、nav
├── requirements.txt
└── report/          # 本报告与截图
```

`docs/` 放页面源文件，`mkdocs.yml` 的 `nav` 决定左侧导航顺序（路径相对 `docs/`，不能写成 `docs/index.md`），`site/` 是构建产物，已写入 `.gitignore`，不提交到仓库。

![项目结构与配置](images/02-structure.png)

### 2.3 本地构建或预览

在独立虚拟环境中安装依赖并构建，`--strict` 会把断链、缺页等警告当作错误：

```bash
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python -m mkdocs build --strict
python -m mkdocs serve
```

本地打开 `http://127.0.0.1:8000/`，逐页检查了导航、表格、代码块和页面间链接。

![本地构建成功](images/03-build.png)

### 2.4 Pages 设置

`Settings` → `Pages` → `Build and deployment` → `Source` 选择 **GitHub Actions**。这样发布由工作流完成，不需要 `gh-pages` 分支。

![Pages 发布来源](images/04-pages.png)

### 2.5 Actions 首次构建和部署

推送后 `Deploy MkDocs to GitHub Pages` 自动运行，`build` 与 `deploy` 两个任务均为绿色。`build` 负责安装依赖、构建并上传 `site/`，`deploy` 通过 `needs: build` 在其成功后发布。

![首次部署成功](images/05-actions.png)

### 2.6 网站访问与四页导航检查

访问 `https://macy1124.github.io/my-docs/`，依次打开首页、关于、使用指南、API 参考，确认导航、表格、JSON 代码块与文内链接均正常。

![网站效果](images/06-site.png)

### 2.7 第二次推送与自动更新验证

在 `docs/index.md` 末尾新增一句可辨认的文字后推送，**没有点击手动部署**，而是观察新的 `push` 自动触发运行。运行成功后刷新网站，新增文字出现。

- 对应提交链接：<!-- 待填：第二次提交的 commit URL -->
- 对应 Actions 运行链接：<!-- 待填：第二次运行的 Actions URL -->

![第二次自动部署](images/07-second-deploy.png)

## 3. 问题与解决

<!-- 按实际填写。若未遇到错误，写明核对过的日志与配置。 -->

核对项：

1. `mkdocs build --strict` 本地无警告，说明导航与链接没有断链。
2. Actions 日志中 `Install dependencies` 与 `Build documentation` 均无报错。
3. `deploy` 任务的 `Deploy to GitHub Pages` 步骤输出了站点地址，环境为 `github-pages`。
4. 修改 `report/README.md` 后未触发部署，符合 `paths` 过滤预期。

## 4. 原理理解

1. **`docs/` 和 `site/` 各保存什么？为什么不用手工修改 `site/`？**
   `docs/` 保存 Markdown 源文件，是唯一需要人工维护的内容；`site/` 是 MkDocs 根据源文件和配置生成的 HTML/CSS/JS 产物。`site/` 完全由构建决定，手改会在下次构建时被覆盖，因此不提交、不手改，只作为工作流的上传对象。

2. **本次工作流在什么情况下自动运行？**
   当 `docs/**`、`mkdocs.yml`、`requirements.txt` 或工作流文件本身被推送到 `main` 时运行；`workflow_dispatch` 允许在 Actions 页面手动触发，用于首次重试或排错。

3. **`build` 与 `deploy` 两个任务有什么区别？**
   `build` 在普通环境中安装依赖、执行 `mkdocs build` 并把 `site/` 上传为 artifact，只需要读权限；`deploy` 依赖 `build` 成功，使用 `pages: write` 与 `id-token: write` 权限，把 artifact 发布到 `github-pages` 环境，并输出最终网址。

4. **只修改 `report/README.md` 会触发部署吗？为什么？**
   不会。`on.push.paths` 只包含 `docs/**`、`mkdocs.yml`、`requirements.txt` 和工作流文件，报告目录不在其中，因此不会被判定为需要重建网站。这是有意设计，避免无关改动反复发布。

5. **本次方案为何无需创建 `gh-pages` 分支？**
   官方 Pages Actions 方案把构建产物作为 workflow artifact 直接交给 Pages 托管，不再要求从某个分支读取文件，所以没有 `gh-pages` 分支，也不需要给 Actions 额外的分支写权限或访问令牌。
