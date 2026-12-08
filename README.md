[![Crowdin](https://badges.crowdin.net/glow-prow/localized.svg)](https://crowdin.com/project/glow-prow)

## 本地开发

固定监听 **`8083`** 端口（完整多项目端口规范见工作区根目录 [PORTS.md](../PORTS.md)）：

```bash
npm run dev
```

启动后可通过 `http://localhost:8083/src/data/<locale>/<category>.json` 访问。主站前端（`8080`）在设置页将远程翻译文本源切换为 `local-test` 后，会通过 `/lang-local` 代理到 `http://localhost:8083/src/data`。
