# Medusa 中文文档

Medusa v2 中文文档 - 面向开发者和业务人员的完整指南

## 本地开发

### 安装依赖

```bash
pip install mkdocs-material
```

### 启动开发服务器

```bash
mkdocs serve

# 静默模式 只显示 ERROR及以上
mkdocs serve -q

mkdocs serve 2>&1 | grep -E "(ERROR|CRITICAL)"
```

访问 http://localhost:8081 查看文档。

### 构建生产版本

```bash
mkdocs build
```

构建产物将输出到 `site/` 目录。

## 部署

### GitHub Pages

在项目根目录运行：

```bash
mkdocs gh-deploy
```

这会自动构建并部署到 GitHub Pages。

### 其他平台

将 `site/` 目录部署到任何静态站点托管服务（如 Vercel、Netlify、Cloudflare Pages 等）。

## 项目结构

```
docs/
├── index.md          # 首页
├── user-guide/       # 用户指南
├── book/             # 学习指南
└── resources/        # 资源文档
```

## 配置

文档配置在 `mkdocs.yml` 中，包含站点信息、导航结构和主题设置。
