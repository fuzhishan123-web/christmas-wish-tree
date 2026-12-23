# 圣诞许愿树 · Christmas Wish Tree

一棵由粒子组成的圣诞树，飘雪、烟花、地面光尘，粉色的手写 *Merry Christmas*。
写下一句愿望，它会化成一颗星星挂到树上，轻轻闪烁，一直亮着。

纯前端单文件，**双击 `index.html` 就能用**，不需要服务器、不需要构建、不联网也能跑（音乐已内嵌）。

![预览](assets/cover.png)

## 在线体验

**https://fuzhishan123-web.github.io/christmas-wish-tree/**

打开就能许愿，数据只存在你自己的浏览器里。

## 下载桌面版（Windows）

不想开浏览器？下载桌面常驻版，半透明铺满桌面，可以一边用电脑一边看雪。

**[⬇ 下载 Christmas Wish Tree 桌面版](https://github.com/fuzhishan123-web/christmas-wish-tree/releases/latest)**

1. 下载 `christmas-tree-desktop-win64.zip`，解压到任意位置（建议非 C 盘）
2. 双击 `ChristmasTree.exe` —— **第一次运行会自动在桌面创建「圣诞许愿树」快捷方式**，之后点图标即可
3. 若提示「已保护你的电脑」，点「更多信息 → 仍要运行」（本版未签名）

快捷键：`Ctrl+Alt+J` 鼠标穿透 · `Ctrl+Alt+H` 隐藏/显示 · `Ctrl+Alt+F` 放烟花。
系统要求 Windows 10/11 64 位。

macOS 用户请直接用上面的网页版（Chrome/Edge 可「安装此站点为应用」）。

## 功能

- **粒子圣诞树**：约 20 万粒子构成 11 层枝浪，42 条枝条撑起轮廓，外层包一条连续螺旋光带
- **许愿**：输入愿望 → 化成星光飞进树里，点树上的光可以查看内容
- **愿望清单**：可单条删除、可一键清空，删除后树上对应光点同步熄灭
- **飘雪 / 烟花 / 地面光尘**：烟花自动施放，也可以手动连放三发
- **全屏铺满 / 纯净模式**：投影、投屏、当桌面壁纸背景都合适
- **背景音乐**：内嵌一段《Jingle Bells》欢快版，52 秒无缝循环，可随时开关
- **高分屏适配**：画布像素比跟随设备（最高 3 倍），缩放窗口不会糊

![愿望清单](assets/wish-list.png)

## 隐私

- **没有任何后端**，页面不发送任何数据，也没有统计脚本
- 愿望只保存在**你自己浏览器的 localStorage** 里，换用户、换设备、换浏览器互不可见
- 首次打开树是空的，作者写的内容不会跟着代码发给任何人
- 清除浏览器站点数据 = 愿望清空，请自行留意

## 使用

### 本地直接打开

下载或 clone 后双击 `index.html`。Chrome / Edge / Safari 新版均可。

> 若浏览器限制本地文件加载 ES Module，可在目录里起一个静态服务：`python3 -m http.server 8000`，再访问 `http://localhost:8000`。

### 部署到 GitHub Pages

1. 仓库 → **Settings → Pages**
2. Source 选 **Deploy from a branch**，分支 `main`、目录 `/ (root)`，保存
3. 等 1 分钟左右，访问 `https://<用户名>.github.io/<仓库名>/`

## 自定义

| 想改什么 | 位置 |
| --- | --- |
| 标题文字 / 年份 | 搜 `Merry Christmas`、`2026`（`TEXTS` 里的 `en` / `yr`） |
| 主色调 | 搜 `0xff72b8`、`0xff4197` 等粉色系色值，换成自己的配色 |
| 背景音乐 | 搜 `const SRC = 'data:audio/webm;base64,`，把 base64 换成自己的音频（WebM/Opus 循环最顺，改动后建议同步改 `VOL` 音量） |
| 树高 / 粗细 | 搜 `TREE_H`、`TREE_R` |
| 粒子数量 | 搜 `N_MAIN`、`N_GAR`（数值越大越密，也越吃显卡） |
| 默认机位 | 搜 `pitch: 0.30` |

## 技术栈

- [three.js](https://threejs.org/) 0.160（jsDelivr CDN，ES Module）
- 全部粒子走自定义 ShaderMaterial，CPU 端只在初始化时建点
- 音频用 Web Audio 解码 + `AudioBufferSourceNode.loop` 做无缝循环
- 无构建步骤、无依赖安装：所有逻辑（含内嵌音频）都在 index.html 里

## 兼容性

Chrome / Edge / Firefox / Safari 新版。移动端已做粒子数与画幅降级，竖屏会自动隐藏左下角落款。

## License

[MIT](LICENSE)
