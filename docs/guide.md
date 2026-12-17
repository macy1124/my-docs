# 使用指南

1. 修改 docs 目录中的 Markdown 文件。
2. 在本地预览并检查页面及链接。
3. 提交修改并推送到 main 分支。
4. 在 Actions 页面查看构建与部署状态。
5. 打开网站检查内容是否更新。

## 常用命令

- python -m mkdocs serve：本地预览。
- python -m mkdocs build --strict：构建网站并严格检查警告。

```bash
# 首次使用：准备虚拟环境并安装依赖
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt

# 本地预览（默认 http://127.0.0.1:8000/）
python -m mkdocs serve
```

## 本地检查清单

| 检查项 | 方法 | 通过标准 |
| --- | --- | --- |
| 导航是否完整 | 逐页点击左侧菜单 | 四页都能打开 |
| 链接是否有效 | `build --strict` | 无警告、无失败 |
| 代码块是否正常 | 打开 API 页 | JSON 高亮显示 |
| 中文是否正常 | 查看任意页面 | 无乱码 |

## 常见问题

如果 PowerShell 提示禁止运行脚本，可改用 Git Bash 执行 `source .venv/Scripts/activate`，不需要修改系统执行策略。

修改完成后不要提交 `site/`，它由工作流重新生成。

- 返回[首页](index.md)
- 查看[API 参考](api.md)
