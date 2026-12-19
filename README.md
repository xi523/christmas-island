# 圣诞小岛（Christmas Island）

一座纯前端实现的 3D 互动冬日小岛与立体翻页圣诞贺卡网页。

- **在线体验**：https://xi523.github.io/christmas-island/

## 画面预览

### 3D 圣诞小岛
![3D 圣诞小岛全景](./docs/island-overview.jpg)

### 雾面擦霜贺卡 & 立体翻页信笺

| 雾面玻璃擦霜贺卡封面 | 立体翻页圣诞信笺内页 |
| :---: | :---: |
| ![雾面玻璃擦霜贺卡封面](./docs/card-front.jpg) | ![立体翻页圣诞信笺内页](./docs/card-open.jpg) |

## 功能亮点

- **3D 可探索雪岛**：基于 Three.js 构建，支持上下左右拖动旋转、切换视角（低角度 / 初始视角 / 俯瞰）、点击雪地漫步，以及近距离欣赏树顶星饰。
- **四间雪屋与立体翻页贺卡**：白猫、小鹿、雪人、小熊四套冬日主题插画贺卡，支持物理弹簧 3D 翻页、玻璃窗擦霜互动与动态水珠光影。
- **自定义写信送朋友**：可自定义收件人、信笺正文与落款，并生成圣诞明信片长图保存分享。
- **内置圣诞八音盒配乐**：纯前端 Web Audio 合成旋律，支持随时开关。
- **零依赖开箱即用**：纯静态 HTML / CSS / JavaScript，字体与 Three.js 均已本地内置，无需构建工具与外部 CDN，手机与桌面端均可流畅打开。

## 本地运行

项目为纯静态网页，拉取代码后用任意本地静态服务器启动即可（直接双击 `index.html` 可能受浏览器本地文件跨域限制，建议使用本地服务）：

```bash
# 方式一：Python 3
python3 -m http.server 8080

# 方式二：Node.js
npx serve .
```

启动后在浏览器访问 `http://localhost:8080` 即可体验。

## 目录结构

```text
.
├── index.html          # 主页面入口与四封默认圣诞信笺结构
├── app.js              # 贺卡翻页、擦霜、自定义写信与导出卡片图逻辑
├── island.js           # Three.js 3D 圣诞小岛与雪景交互
├── audio.js            # 音频上下文与开关控制
├── music-box.js        # Web Audio 圣诞八音盒旋律合成
├── card-light.js       # 贺卡动态光影
├── foil.js             # 烫金/反光质感效果
├── winter-finale.js    # 集齐四封信后的冬日祝福收尾动画
├── host.js             # 宿主环境与视口安全区适配
├── styles.css          # 贺卡与整体样式
├── island.css          # 3D 小岛界面样式
├── mobile.css          # 移动端响应式适配
├── assets/             # 冬日插画素材（WebP）
├── vendor/             # 本地内置 Three.js 与开源字体（OFL 协议）
└── docs/               # README 预览截图
```

## 字体许可

项目内置字体均遵循 SIL Open Font License (OFL)，版权声明保留于 `index.html` 注释中。
