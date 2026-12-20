# LEON 3D：尸潮突围（iPhone 主屏幕版）

## 重要说明
这是一个 PWA 网页应用包，不是经过 Apple 签名的原生 IPA。
iPhone 需要通过 HTTPS 网站首次打开，才能安装到主屏幕。
游戏使用 Three.js CDN，因此首次加载 3D 引擎需要联网。

## 安装到 iPhone
1. 将整个文件夹内容部署到一个支持 HTTPS 的静态网站（例如 GitHub Pages）。
2. 用 iPhone Safari 打开部署后的 `index.html` 页面。
3. 点击 Safari 的“分享”按钮。
4. 选择“添加到主屏幕”，然后点击“添加”。
5. 回到主屏幕，点击 LEON 3D 图标启动。

## 操作
- 电脑：WASD 移动、鼠标控制视角、鼠标左键射击、R 换弹。
- iPhone：左下摇杆移动；在画面右侧拖动调整视角；射击与换弹按钮。

## 文件
- index.html：游戏本体
- manifest.webmanifest：桌面应用配置
- sw.js：应用外壳缓存
- icons/：应用图标
