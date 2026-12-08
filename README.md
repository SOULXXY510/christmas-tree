# Christmas Tree · 3D 粒子 + 手势控制

一个单页面的圣诞树：三千多颗发光粒子组成螺旋圣诞树，可以换成花、文字、星云，
支持鼠标/手指拖动，也支持**用摄像头识别手掌**来操控。

- 线上地址：https://soulxxy510.github.io/christmas-tree/
- 技术：纯 HTML + Canvas 2D 3D 投影，无框架、无构建
- 手势识别：MediaPipe HandLandmarker（模型与 wasm 已放在 `vendor/`，不依赖外网 CDN）

## 玩法

| 操作 | 效果 |
| --- | --- |
| 拖动 / 手指滑 | 旋转整个粒子云 |
| 点一下 | 切换形态（树 → 花 → 文字 → 星云） |
| 右上「形态」 | 同上 |
| 右上「手势开启」 | 请求摄像头，开始识别手掌 |

开启手势之后：

- **手掌左右移动** → 粒子云跟着旋转
- **手掌上下移动** → 俯仰
- **捏合（拇指 + 食指）** → 换一个形态
- **张开或收拢手掌** → 粒子放大 / 收紧
- 手划过的地方，粒子会被搅成一个小漩涡

没有摄像头、或者拒绝了权限，页面会自动退回「拖动 + 点击」模式，不影响观看。

## 本地预览

因为用到了 ES module 和摄像头，必须通过 http(s) 打开，不能双击 `index.html`：

```bash
python -m http.server 8765
# 然后打开 http://127.0.0.1:8765/
```

手机同局域网时，把 `127.0.0.1` 换成电脑的局域网 IP 即可（摄像头需要 https 或 localhost，
所以手机上测试手势建议直接用线上地址）。

## 目录

```
index.html                页面本体（粒子 + 手势逻辑）
vendor/vision_bundle.mjs  MediaPipe tasks-vision
vendor/hand_landmarker.task  手部关键点模型
vendor/vision_wasm_*.{js,wasm}  wasm 运行时
preview.png               效果图
```

## License

代码随意使用；MediaPipe 模型与运行时遵循其 Apache-2.0 许可。

## 结尾「合影」

右上角「合影」按钮：12 颗圆形照片会绕在树上，拼成一颗心；
再点一次换成「挂在树上」，再点一次散成星空。

- 放自己的照片：把图片放进仓库 `photos/` 目录，然后编辑 `index.html` 里的 `PHOTOS` 数组：
  ```js
  const PHOTOS = [
    { src: 'photos/01.jpg' },
    { src: 'photos/02.jpg' },
  ];
  ```
  照片数量随意，页面会自动按数量排布。
- 没有照片时会显示带编号的占位圆。