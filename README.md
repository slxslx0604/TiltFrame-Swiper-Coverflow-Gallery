# Use Swiper Photo Carousel

一个摄影作品图片轮播页面。页面使用 Swiper 的 Coverflow 效果完成循环轮播，并在图片层额外控制两侧图片的固定倾斜、亮度和入场摆动。

Swiper 的 CSS 和 JavaScript 已放在项目内，部署时不依赖外部 CDN。

## 功能

- 自动播放和鼠标拖拽切换
- 居中主图和两侧 3D 景深层次
- 两侧图片固定向主图方向倾斜
- 点击侧图切换到对应图片
- 可选的首次加载摆动
- 桌面端、移动端和大屏尺寸适配
- 可选的两侧模糊模式

## 运行

这个项目是静态页面，直接打开 `index.html` 即可预览。

需要用本地服务器时，可以在项目目录执行：

```bash
python3 -m http.server 8000
```

然后访问浏览器中的本地地址。

## 目录

```text
.
|-- hero-photo/              # 轮播摄影图片
|-- vendor/swiper/           # 本地 Swiper 11.2.10 资源
|-- index.html               # 页面结构和 Swiper 参数
|-- style.css                # 图片视觉样式和 CSS 参数
`-- README.md
```

## 常用参数

轮播交互和 Coverflow 参数集中在 `index.html` 的 `sliderConfig`：

```js
const sliderConfig = {
  autoplayDelay: 3500,
  transitionDuration: 1500,
  sideTiltAngle: 30,
  desktopSideSpacing: 200,
  mobileSideSpacing: -80,
  desktopSideDepth: 800,
  mobileSideDepth: 200,
  sideBrightness: 0.35,
  sideHoverBrightness: 0.75,
  sideScale: 0.9,
  introSwing: true,
  introSwingDuration: 1100,
  introSwingAngle: 2.5,
  dragThreshold: 5,
  touchRatio: 1.5,
  longSwipeRatio: 0.25,
}
```

| 参数 | 作用 |
| --- | --- |
| `sideTiltAngle` | 两侧图片向主图方向倾斜的角度 |
| `desktopSideSpacing` / `mobileSideSpacing` | 两侧图片和主图的横向排布关系 |
| `desktopSideDepth` / `mobileSideDepth` | 两侧图片相对主图向后退的景深距离 |
| `autoplayDelay` | 自动播放时每张主图停留的时间 |
| `transitionDuration` | 切换动画时长 |
| `sideScale` | 两侧图片相对主图的缩放比例 |
| `sideBrightness` | 两侧图片默认亮度 |
| `sideHoverBrightness` | 鼠标悬停侧图时的亮度 |
| `introSwing` | 是否启用首次加载摆动 |
| `introSwingDuration` / `introSwingAngle` | 首次摆动的时长和幅度 |
| `dragThreshold` / `touchRatio` / `longSwipeRatio` | 拖拽触发和手感参数 |

容器尺寸和图片外观参数集中在 `style.css` 顶部的 `.hero-slider` CSS 变量：

```css
--slider-height: 50vh;
--slide-min-width: 320px;
--slide-max-width: 52vw;
--slide-radius: 8px;
--swiper-padding-y: 20px;
--side-blur: 3px;
```

## 模糊模式

默认效果只让两侧图片变暗。需要让两侧图片同时模糊时，给最外层轮播区域加上 `blur-mode`：

```html
<section class="hero-slider blur-mode">
```

## 实现说明

Coverflow 的位移和 Z 轴深度由 Swiper 控制。图片本身的固定左右倾斜和亮度效果放在 `img` 上，避免覆盖 Swiper 在 `.swiper-slide` 上使用的 `transform` 过渡。这样自动播放和鼠标拖拽都能保持连续滚动。
