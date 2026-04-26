# Quick Zodiac

最轻量的星座性格测试静态网页 —— 单文件 `index.html`，无构建步骤，无依赖。

基于 8 道选择题，分析性格倾向并匹配最契合的星座（不依赖出生日期）。

## 本地预览

```bash
# 任选其一
python3 -m http.server 3000
npx serve .
```

打开 http://localhost:3000

## 部署到 GitHub Pages（最简单）

手机浏览器打开：
`https://github.com/jiakaihang/HelloWorld/settings/pages`

- **Source** 选 `Deploy from a branch`
- **Branch** 选 `claude/mbti-test-webapp-Uz6Wl`，路径选 `/ (root)`
- 点 **Save**

部署后访问：`https://jiakaihang.github.io/HelloWorld/`

## 部署到 Vercel

`https://vercel.com/new` → Import 仓库 → 选分支 `claude/mbti-test-webapp-Uz6Wl` → Deploy。
