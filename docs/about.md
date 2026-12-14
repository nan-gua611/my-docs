# 关于本站

本站是《开源软件开发》课程实验七的静态文档站点，主题为 **GitHub Actions 自动部署静态文档**。

## 实验目的

1. 检查并配置 Git 环境，完成 SSH 密钥配置和 GitHub 身份认证；
2. 创建 MkDocs 静态文档项目并正确组织文档目录；
3. 使用 Markdown 编写包含班级、姓名、学号等个人信息的技术文档；
4. 配置 MkDocs 主题、导航和站点信息；
5. 编写 GitHub Actions 工作流，实现文档自动构建和部署；
6. 配置 gh-pages 部署分支并访问部署后的静态网站。

## 技术栈

- **Git**：版本控制与代码推送
- **Markdown**：文档编写
- **MkDocs + Material 主题**：静态网站生成
- **GitHub Actions**：持续集成与持续部署
- **GitHub Pages / gh-pages 分支**：静态网站托管

## 工作原理

Markdown 源文件保存在 `main` 分支，当推送涉及文档或配置文件的修改时，GitHub Actions 工作流被触发，自动安装 MkDocs、构建 `site` 目录，并将构建结果部署到 `gh-pages` 分支，由 GitHub Pages 对外发布网站。

---

**个人信息**

- 班级：计科一班
- 姓名：杨奕
- 学号：202403050102
