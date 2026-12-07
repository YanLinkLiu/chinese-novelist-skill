# 内置浏览器组件

小说书房完全离线运行。以下文件是随包附带的浏览器端库，不是 Node 运行时依赖，启动无需安装或构建。

| 文件 | 版本 | 许可 |
| --- | --- | --- |
| web/vendor/markdown-it.min.js | markdown-it 15.0.3 | MIT（`web/vendor/markdown-it.LICENSE`） |
| web/vendor/purify.min.js | DOMPurify 3.4.17 | Apache-2.0（`web/vendor/DOMPurify.LICENSE`），另附 MPL-2.0（`web/vendor/DOMPurify.LICENSE-MPL`） |

上述组件的版权与许可声明保留在同目录的 LICENSE 文件中；本项目的 MIT 许可不替代这些第三方许可。压缩分发文件保留了上游的 source-map 注释，但运行时不需要 source map，故未随包提供。
