# 幸运号码生成器

纯 HTML/CSS/JavaScript 静态网站，可直接部署到 GitHub Pages。

## 功能
- 每次点击生成 1–36 中 6 个不重复号码
- 另外生成 1–16 中 1 个特别号码
- 主号码自动从小到大排列
- 使用浏览器 `crypto.getRandomValues()` 生成随机数
- 无需安装依赖或后端服务

## 本地预览
直接用浏览器打开 `index.html`。

## 发布到 GitHub Pages
1. 登录 GitHub，创建一个新的 Public repository，例如 `lucky-number-generator`。
2. 将本文件夹中的 `index.html` 上传到仓库根目录（不要放进额外子文件夹）。
3. 打开仓库的 **Settings → Pages**。
4. 在 **Build and deployment** 中选择 **Deploy from a branch**。
5. Branch 选择 **main**，目录选择 **/(root)**，点击 **Save**。
6. 等待 GitHub Pages 部署完成，页面会显示网站地址，通常为：
   `https://你的GitHub用户名.github.io/lucky-number-generator/`

如果仓库名使用 `你的GitHub用户名.github.io`，网站地址则通常是 `https://你的GitHub用户名.github.io/`。
