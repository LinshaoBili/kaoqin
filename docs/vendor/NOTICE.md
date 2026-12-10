# 第三方库说明

`docs/vendor/` 下的两个文件是**原样内置**的第三方库（离线可用，不走 CDN）。
它们不是本项目的代码，版权与许可归各自作者。

| 文件 | 项目 | 版本 | 许可 | 用途 |
|---|---|---|---|---|
| `jsQR.js` | [jsQR](https://github.com/cozmo/jsQR) | 1.x（webpack UMD 构建） | Apache-2.0 | 网页版扫码：本地解码摄像头画面，不上传任何图像 |
| `qrcode.js` | [qrcodejs](https://github.com/davidshimjs/qrcodejs)（Kazuhiko Arase） | 1.0.0 | MIT | 网页版绘制考勤码二维码 |

- 两者都是**纯前端**运行：二维码生成与识别都在本机完成，不经过网络。
- jsQR 的 Apache-2.0 要求保留版权与许可声明；升级或替换该文件时，请连同本文件一起更新。
- qrcode.js 的 MIT 声明在文件头（`Copyright (c) 2009 Kazuhiko Arase`）。

考勤码的数据格式见 `shared/src/ScanCode.kt`（`KQ1|<学号>|<4 位校验>`），
网页端对应 `docs/qr-payload.js`。
