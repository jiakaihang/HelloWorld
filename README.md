# Quick MBTI

最轻量的 MBTI 性格测试静态网页 —— 单文件 `index.html`，无构建步骤，无依赖。

## 本地预览

```bash
# 任选其一
python3 -m http.server 3000
npx serve .
```

打开 http://localhost:3000

## 部署到 Vercel

最快路径（推荐）：

1. 访问 https://vercel.com/new
2. 选择 GitHub 仓库 `jiakaihang/helloworld`，分支 `claude/mbti-test-webapp-Uz6Wl`
3. **Project Name** 填 `quick-mbti`（或自定义），框架选 **Other**
4. **Root Directory** 保持仓库根目录，直接点 Deploy

部署成功后默认域名为 `quick-mbti.vercel.app`（若被占用，Vercel 会自动加后缀）。

也可以本地用 CLI：

```bash
npm i -g vercel
vercel --prod
```
