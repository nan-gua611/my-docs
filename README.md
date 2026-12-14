# my-docs

《开源软件开发》实验七——使用 GitHub Actions 自动部署 MkDocs 静态文档站点。

## 项目用途

本项目演示如何通过 GitHub Actions 工作流，把 Markdown 编写的文档自动构建为静态网站并部署到 GitHub Pages。

- 文档源文件位于 `docs` 目录
- 站点配置位于 `mkdocs.yml`
- 自动部署工作流位于 `.github/workflows/deploy.yml`
- 构建后的静态文件由工作流推送到 `gh-pages` 分支

## 网站地址

https://nan-gua611.github.io/my-docs/

## 本地使用

```
pip install mkdocs mkdocs-material
mkdocs serve
```
