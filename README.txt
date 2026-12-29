象棋 AI 助手 — 本地 Pikafish WASM 接入准备包

重要说明
- 当前包仍是棋盘原型，不包含已编译的 Pikafish WASM 引擎或 NNUE 权重，因此还不能声称已经完成本地 AI 计算。
- 已确认存在社区公开的 Pikafish WebAssembly 构建方案： https://github.com/brianhliou/pikafish-wasm
- Pikafish 官方项目：https://github.com/official-pikafish/Pikafish （GPL-3.0）
- 社区构建说明要求启用 COOP: same-origin 与 COEP: require-corp，才能使用 SharedArrayBuffer/pthreads；NNUE 权重约 51 MB，首次需下载。

为什么不能直接双击 index.html 使用多线程引擎？
浏览器的多线程 WASM 需要 HTTPS（或 localhost）及跨源隔离响应头。iPhone 访问时也必须从提供这些响应头的 HTTPS 站点打开。普通文件打开或 Sideloadly 并不能解决这些条件。

推荐部署方式
1. 将本目录部署到支持自定义响应头的 HTTPS 静态托管服务。
2. 为所有页面响应配置：
   Cross-Origin-Opener-Policy: same-origin
   Cross-Origin-Embedder-Policy: require-corp
3. 按社区 WASM 项目的 README 构建/获取 wasm、worker、JS glue 和 NNUE 文件，并按其许可要求保留 GPL-3.0 许可证及对应源码/源码获取方式。
4. 将引擎文件放入网站指定的 engine/ 目录，再开发 UCI worker 适配层与棋盘 X-FEN/走法协议。
5. iPhone 用 Safari 打开 HTTPS 地址，选择“添加到主屏幕”。这属于浏览器/PWA 本地运算，不是原生 IPA。

当前进度
- 棋盘原型：有
- Pikafish WASM 构建路线：已找到公开方案
- WASM/worker/NNUE 实体文件：未包含
- UCI 到棋盘的完整适配：未完成
- 原生 IPA：未生成

不要把 jj.dylib 当作 Pikafish 引擎文件；它是另一份 iOS 动态库，不能替代 WASM 引擎。
