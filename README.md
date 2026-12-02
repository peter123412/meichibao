# 水墨肖像 · 个人主页 🏮

一方以「水墨 · 红印」为题的东方风个人主页，纯静态、零依赖，可直接挂到 GitHub Pages。

> 山有木兮木有枝，心悦君兮君不知。

## ✨ 页面亮点

- **水墨视觉**：宣纸底纹 + 墨色远山 + 朱砂印章 + 烫金细线，整体如一幅缓缓展开的画卷
- **开场立轴**：照片被做成「卷轴」——木质画轴、吊绳、流苏、朱红印章，鼠标移动会随光影轻轻转动画轴
- **三行情书**：夜色墨底上悬浮三张信笺，点一点会亮起并浮出隐藏的批注
- **摇签求签**：点击「摇一摇」签筒轻晃，随后翻出一支「签」——含签等、古典诗句与今日祝语，求签次数会保存在浏览器里
- **琴音**：右上角「琴」按钮，用 WebAudio 合成的五声音阶（宫商角徵羽）拨弦，安静温柔
- **氛围细节**：飘落的花瓣与金点、远山随滚动视差、滚动淡入、印章落款
- **全站自适应**，支持 `prefers-reduced-motion`（减少动效）

## 📁 文件结构

```
meichibao/
├─ index.html          ← 整个网站（样式与脚本都在里面）
├─ meichibao.jpg       ← 主视觉照片（开场卷轴使用）
├─ favicon.svg         ← 朱砂印章小图标
├─ README.md
└─ .nojekyll           ← GitHub Pages 用，别删
```

> 目录里的 `yxq-*.png / yxq-*.jpg` 是上一版页面遗留的素材，当前页面**未引用**，可放心删除。

## 🚀 挂到 GitHub Pages

1. 在 GitHub 新建一个仓库，例如 `meichibao`
2. 把本目录下的 **所有文件** 上传到仓库根目录（`index.html` 必须在根目录）
3. 打开仓库的 **Settings → Pages**
4. **Build and deployment** 选择：
   - Source: `Deploy from a branch`
   - Branch: `main`（或 `master`），目录选 `/ (root)`
5. 保存，等 1 分钟左右，访问：
   - `https://你的用户名.github.io/meichibao/`
   - 若仓库名是 `你的用户名.github.io`，则访问 `https://你的用户名.github.io/`

> 页面使用相对路径，放在任意子路径下都能正常显示。

## 💻 本地预览

在项目目录里启动任意静态服务器即可，例如：

```bash
python -m http.server 8000
```

然后浏览器打开 `http://localhost:8000`。

## 🎨 想自己改点什么

### ① 换名字（最重要）

打开 `index.html`，拉到 `<script>` 开头，找到 `CONFIG`：

```js
const CONFIG = {
  name: '没吃饱',          // ← 改成真正的名字（中文）
  nameEn: 'MEI CHI BAO'    // ← 改成拼音 / 英文
};
```

改完这两行，页面里所有出现名字的地方（导航、标题、印章、签名、页脚、标签页标题）都会自动更新。

> 想让社交分享预览（`<meta property="og:*">`）也同步，再在文件里搜索替换 `没吃饱` / `MEI CHI BAO` 即可。

### ② 换照片

把新照片命名为 `meichibao.jpg` 覆盖当前文件即可（开场卷轴会自动裁切为 4:5 竖幅）。若想用别的文件名，改 `index.html` 里这一处：

```html
<img src="meichibao.jpg" alt="她的水墨肖像" ...>
```

### ③ 改文案 / 诗句 / 签文

| 想改的内容 | 搜索关键字 |
| --- | --- |
| 开场标题、副标题、简介 | `hero-poem`、`hero-desc` |
| 「初见」正文与资料卡 | `about-copy`、`profile-grid` |
| 三行情书文案 | `poem-line`、`poem-note` |
| 求签签文 | `const FORTUNES` |
| 页脚落款 | `footer` |

---

愿所有星光，都落在她肩上。♡
