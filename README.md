# Portable Drive Center 官网（GitHub Pages）

这是一个纯静态中文网站，使用 HTML、CSS 和原生 JavaScript 编写，可直接部署到 GitHub Pages，不需要 Node.js、构建工具或后端服务器。

## 文件结构

```text
portable-drive-center-site/
├── index.html
├── .nojekyll
├── README.md
└── assets/
    ├── favicon.svg
    ├── script.js
    └── style.css
```

## 发布到 GitHub Pages

1. 登录 GitHub，创建一个新仓库，例如 `PortableDriveCenter`。
2. 将本目录中的所有文件上传到仓库根目录（确保 `index.html` 位于根目录，不要只上传外层文件夹）。
3. 打开仓库的 **Settings → Pages**。
4. 在 **Build and deployment** 中选择 **Deploy from a branch**。
5. Branch 选择 `main`，文件夹选择 `/(root)`，点击 **Save**。
6. 等待 GitHub Pages 完成部署。项目站点通常为 `https://你的用户名.github.io/PortableDriveCenter/`。

也可以用 Git 命令推送：

```bash
git init
git add .
git commit -m "Add Portable Drive Center website"
git branch -M main
git remote add origin https://github.com/你的用户名/PortableDriveCenter.git
git push -u origin main
```

## 发布软件下载链接

在 `index.html` 中搜索并替换以下两个占位地址：

- `https://github.com/YOUR_NAME/PortableDriveCenter/releases/latest`
- `https://github.com/YOUR_NAME/PortableDriveCenter`

将 `YOUR_NAME` 换成你的 GitHub 用户名或组织名。把 Windows EXE 上传到仓库的 **Releases** 页面后，官网的下载按钮就会跳转到最新 Release。

## 自定义

- 页面标题、描述、文案：编辑 `index.html`
- 颜色、布局、响应式样式：编辑 `assets/style.css`
- 导航菜单与滚动动画：编辑 `assets/script.js`
- 网站图标：替换 `assets/favicon.svg`

## 说明

GitHub Pages 只托管静态网页。网页不能直接读取访客电脑上的 USB 磁盘、运行本地 Python 程序或执行格式化/弹出等系统操作。实际硬盘管理仍由 Windows 桌面应用完成。

SMART、温度、BitLocker 等桌面端能力会受 Windows 版本、权限、硬盘固件和 USB 硬盘盒支持情况影响。页面中的仪表盘及性能曲线是视觉示意，不代表真实设备数据。
