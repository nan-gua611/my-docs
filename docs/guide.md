# 使用指南

本页记录本实验环境配置与文档维护的关键步骤。

## 一、本地预览文档

安装依赖：

```
pip install mkdocs mkdocs-material
```

启动本地预览服务器：

```
mkdocs serve
```

构建静态文件（结果输出到 `site` 目录）：

```
mkdocs build
```

## 二、编写文档

所有文档源文件位于 `docs` 目录：

- `docs/index.md`：网站首页
- `docs/about.md`：关于页面
- `docs/guide.md`：指南页面
- `docs/api.md`：API 参考页面

新增页面后，需要在 `mkdocs.yml` 的 `nav` 中登记导航项。

## 三、提交与自动部署

修改文档后依次执行：

```
git add .
git commit -m "更新文档"
git push origin main
```

推送后，GitHub Actions 会自动构建并部署网站。只有 `docs/**`、`mkdocs.yml` 或工作流文件发生变化时才会触发部署。

## 四、常见问题

- 网站打不开：确认已等待 1—2 分钟完成首次部署，并检查 `gh-pages` 分支是否生成了 HTML 文件。
- 样式缺失：确认 Material 主题已正确安装并在 `mkdocs.yml` 中配置为 `theme.name: material`。
- 工作流权限不足：在 Settings → Actions → General → Workflow permissions 中选择 Read and write permissions。

---

**个人信息**

- 班级：计科一班
- 姓名：杨奕
- 学号：202403050102
