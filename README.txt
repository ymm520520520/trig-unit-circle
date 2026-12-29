三角单位圆 PWA 文件包

文件说明：
- index.html：单位圆主页面（可拖动、滑动角度条、输入角度）
- manifest.webmanifest：应用名称、桌面图标和独立窗口配置
- sw.js：离线缓存
- icons/：应用图标

重要：
PWA 不能仅靠本地 HTML 文件直接安装。需要先把本文件夹中的全部文件部署到 HTTPS 网站（例如 GitHub Pages）。
部署后，用 Android Chrome 打开网站，再点右上角菜单，选择“安装应用”或“添加到主屏幕”。
安装后首次打开联网缓存完成，之后可离线使用。
