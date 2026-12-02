# 人海相逢，灯火成家

写给我的夫人的雪夜小家。庆幸在亿万人海中相遇，愿把往后的三餐四季，慢慢过成家。

保留雪夜松林、双层木屋、爱心气球、炉火、可互动的家具、烟花流星和树下藏信。二楼保留28个相框，以同一张真实照片配28句心意；这些文字表达对未来生活的期许。

电脑：WASD或方向键移动，拖动环视，E互动，Esc合上阅读。手机：左下方向键移动，拖动环视，点击物件互动；相片诗笺支持竖屏，3D漫步可横屏体验。右上角“小屋里的心意”可以直接前往各处。

在项目根目录执行：

```sh
npm --prefix project install
npm --prefix project run build
npm --prefix project run check
npm --prefix project run preview
```

照片来自 `assets/album/photo-01.jpg`，28页共用同一素材，文案在 `project/album-manifest.json`。信件与七个章节在 `project/src/story-data.js`。修改程序贴图后运行 `node project/bake-textures.cjs`。

构建生成根目录 `index.html`，所需照片、模型和贴图内嵌，无运行时CDN依赖。GitHub Pages从main分支根目录发布。

网页使用Three.js 0.160.0（MIT），基础木屋沿用已有场景。页面设有noindex、nofollow、noarchive；持有链接的人仍可访问。
