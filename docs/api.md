# API 参考

本页说明本项目中自动部署工作流与核心配置的作用。

## 一、deploy.yml 工作流配置

工作流文件位于 `.github/workflows/deploy.yml`。

| 配置项 | 作用 |
| --- | --- |
| `on.push.branches: main` | 只在向 `main` 分支推送时触发工作流 |
| `on.push.paths` | 限定只有 `docs/**`、`mkdocs.yml` 或工作流文件变化时才运行 |
| `permissions.contents: write` | 授予工作流写权限，使其能把构建结果推送到 `gh-pages` 分支 |
| `runs-on: ubuntu-latest` | 指定工作流在 Ubuntu 运行器上执行 |
| `actions/checkout@v4` | 检出仓库代码到运行器 |
| `actions/setup-python@v5` | 配置 Python 3.11 环境 |
| `python -m pip install mkdocs mkdocs-material` | 安装 MkDocs 及 Material 主题 |
| `mkdocs build` | 把 Markdown 构建为 `site` 目录中的静态 HTML 文件 |
| `JamesIves/github-pages-deploy-action@v4` | 将 `site` 目录部署到 `gh-pages` 分支 |

## 二、mkdocs.yml 站点配置

| 配置项 | 作用 |
| --- | --- |
| `site_name` | 网站标题 |
| `site_description` | 网站说明 |
| `theme.name: material` | 使用 Material 主题 |
| `nav` | 定义顶部导航顺序 |
| `markdown_extensions` | 启用代码高亮、目录等扩展 |

## 三、分支说明

- `main` 分支：保存 Markdown 源文件、`mkdocs.yml` 和工作流配置。
- `gh-pages` 分支：保存 `mkdocs build` 生成的 HTML 静态文件，由工作流自动维护，不应手工编辑。

## 四、站点访问地址

```
https://nan-gua611.github.io/my-docs/
```

---

**个人信息**

- 班级：计科一班
- 姓名：杨奕
- 学号：202403050102
