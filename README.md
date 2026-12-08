# Christmas Tree

A single-file Christmas tree scene: canvas particles, twinkling lights, falling snow,
a tiny WebAudio "Jingle Bells". No build step, no dependencies.

## 打开

直接双击 `index.html`，或用任意静态服务器：

```bash
python -m http.server 8000
```

然后访问 http://localhost:8000

## 交互

- 点击画面：放一朵礼花
- 右上角「♪ 铃声」：开关 Jingle Bells（首次点击后才出声，浏览器策略要求）
- 右上角「❄ 雪」：开关下雪

## 部署到 GitHub Pages

1. 新建仓库（例如 `christmas-tree`），把这三个文件推到 `main`
2. Settings → Pages → Source 选 `Deploy from a branch`，分支 `main`，目录 `/ (root)`
3. 等一分钟，访问 `https://<用户名>.github.io/christmas-tree/`

`preview.png` 只是效果图，不影响页面。