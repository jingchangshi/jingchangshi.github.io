# 石京昶的个人网站 (shijingchang.cn)

基于 **Hugo** 重构的个人网站，采用极简刊物排版与非结构网格美学（Swiss Editorial × Computational Mesh），完整迁移了原个人站点的 13 篇技术/读书博客、54 篇技术笔记（CFD / Math / Programming / Tool）、在线工具（`massif.js`）及个人简历与论文列表。

## 本地预览

```bash
hugo server -D
```

## 推送到 GitHub

```bash
git init -b main
git add .
git commit -m "feat: migrate personal site to Hugo"
git remote add origin https://github.com/jingchangshi/shijingchang-site.git
git push -u origin main
```

## 使用 Cloudflare Pages 发布

1. 登录 [Cloudflare Dashboard](https://dash.cloudflare.com/) → **Workers & Pages** → **Create** → **Pages** → **Connect to Git**。
2. 选择你的 GitHub 仓库（如 `jingchangshi/shijingchang-site`）。
3. 构建设置（Build settings）：
   - **Framework preset**: `Hugo`
   - **Build command**: `hugo --gc --minify`
   - **Build output directory**: `public`
   - **Environment variable**（可选推荐）: `HUGO_VERSION` = `0.139.0`（或任意 `>= 0.111.3`）
4. 点击 **Save and Deploy**，部署完成后可在 **Custom domains** 绑定 `shijingchang.cn`。
