# sds66 的小站

我的第一个静态网页项目，用原生 HTML + CSS + JavaScript 写成，不依赖任何框架。

## 页面里有什么

- 🎲 **随机决定器**：输入几个选项，随机帮你挑一个
- 🌱 **学习进度条**：用纯 CSS 画出来的进度条

## 本地预览

直接用浏览器打开 `index.html` 即可，不需要安装任何东西。

如果想模拟线上环境，也可以在这个目录里启动一个本地服务器：

```bash
python -m http.server 8000
```

然后访问 `http://localhost:8000`。

## 部署到 GitHub Pages

1. 在 GitHub 新建一个仓库，名字建议 `my-page`
2. 把本项目 push 到该仓库的 `main` 分支
3. 进入仓库的 **Settings → Pages**
4. **Build and deployment** 里 Source 选 **Deploy from a branch**，Branch 选 `main`、目录选 `/ (root)`，保存
5. 等待一两分钟，访问 `https://你的用户名.github.io/my-page/`

## 我学到了什么

- HTML 负责结构，CSS 负责样式，JavaScript 负责交互
- `document.getElementById` 可以在 JS 里找到页面元素
- `addEventListener("click", ...)` 可以响应按钮点击
- `Math.random()` 生成随机数
