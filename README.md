# 接福果 · 转头接水果

一个给中老年人活动头颈的网页小游戏：打开手机前置摄像头，**慢慢左右转头**，用画面下方的小篮子接住掉下来的水果。

- 单局 12 个水果，约 1 分钟，随时可以停
- 支持摄像头头控，也支持手指拖动（手机没摄像头权限时也能玩）
- 全部资源都在本地，不联网也能玩（首次打开之后）

![欢迎页](preview/welcome.png)
![游戏界面](preview/play.png)

## 文件结构

```
fruit-catch/
├── index.html          # 游戏主页面（HTML + CSS + JS 全部在这一个文件里）
├── 启动游戏.bat         # Windows 双击即玩（调用系统自带 PowerShell，无需安装任何东西）
├── 服务.ps1            # 启动器背后的本地网页服务
├── vendor/
│   └── face-api.js     # 人脸检测库（本地文件，不需要外网 CDN）
├── models/
│   ├── tiny_face_detector_model-*.bin / .json   # 轻量人脸检测模型
│   └── face_landmark_68_tiny_model-*.bin / .json # 68 点面部关键点模型
├── preview/            # 截图（可删）
├── 本地预览.bat         # 备选：需要电脑装有 Python 3
└── README.md
```

> 部署时请把整个 `fruit-catch` 文件夹一起上传，`vendor/` 和 `models/` 不能少，否则摄像头模式会提示“人脸识别组件加载失败”。

## 电脑上先看看效果

**Windows（推荐，无需安装任何软件）**：双击 `启动游戏.bat`，它会用系统自带的 PowerShell 启动本地服务并自动打开浏览器：

```
http://localhost:8123/
```

浏览器提示“允许使用摄像头”时点允许，就能用电脑摄像头体验头控。localhost 属于安全上下文，摄像头可以用。

> ⚠️ 不要直接双击 `index.html`——浏览器不允许本地文件调用摄像头，只能“用手指玩”。如果误点了，页面会提示你用启动脚本。

**macOS / Linux**：在该文件夹打开终端运行：

```bash
python3 -m http.server 8000
```

再打开 <http://localhost:8000>。

装了 Python 的 Windows 电脑也可以双击备选的 `本地预览.bat`。

## 放到手机上玩（重要）

手机浏览器只在 **https 网页**里才允许打开摄像头（http 的局域网地址不行，微信内置浏览器也常常不支持）。把整个文件夹上传到任意静态网站托管即可：

| 方式 | 说明 |
| --- | --- |
| Netlify Drop | 打开 <https://app.netlify.com/drop>，把 `fruit-catch` 整个文件夹拖进去，马上得到 https 链接 |
| Cloudflare Pages | 登录后创建 Pages 项目，直接上传文件夹 |
| GitHub Pages | 把文件夹推到仓库，Settings → Pages 选择分支，得到 https 地址 |
| Vercel | 导入文件夹/仓库，一键部署 |

拿到 https 链接后，用手机 **Safari** 或 **Chrome** 打开（不要用微信内置浏览器），点「开始游戏」并允许摄像头。

想在本机临时给手机试玩，也可以用隧道工具（电脑需保持开机，先安装 [cloudflared](https://developers.cloudflare.com/cloudflare-one/connections/connect-networks/downloads/)）：

```bash
python -m http.server 8000
cloudflared tunnel --url http://localhost:8000
```

把 cloudflared 输出的 `https://xxxx.trycloudflare.com` 地址发到手机上打开即可。

## 怎么玩

1. 把手机放在正前方，坐稳，屏幕和眼睛差不多高。
2. 点「开始游戏」，允许使用摄像头。
3. 按提示坐正，让整张脸出现在圆圈里；3 秒倒计时后会记住你的“正前方”。
4. 慢慢左右转头，篮子会跟着移动，把掉下来的水果接住。
5. 一局 12 个水果，结束后会提示休息一下，可以再来一局。

第一次找不到脸、光线太暗或人离得太远时会给出提示；中途脸离开画面，游戏会自动暂停等你回来。

## 适老化设计

- 大字号、大按钮（按钮高度 60px 以上），高对比暖色
- 没有时间倒计时、没有“命数”，接不到不会失败，只鼓励不批评
- 开始前做一次 3 秒校准，记住每个人不同的坐姿和“正前方”
- 转头幅度自动适应：不用刻意转很大，慢慢转就能控制
- 看不到人脸自动暂停，避免玩家对着屏幕干着急
- 每局结束提醒休息，可以随时退出

## 安全提示

- 转头动作要慢、幅度适中，不要猛地转头
- 建议坐着、靠着椅背玩；如出现头晕、颈肩疼痛等不适，请立即停止并休息
- 本游戏只是趣味活动，不能替代康复训练或医疗建议

## 隐私说明

- 摄像头画面只在浏览器本地用 WebAssembly/WebGL 处理，**不上传、不保存、不录音**
- 页面不请求任何第三方接口，模型和库都放在本地文件夹里
- 仅有“最好成绩”保存在浏览器 localStorage 里

## 浏览器要求

- iOS Safari 15+ / Android Chrome 90+（需要 WebGL）
- 必须 https 或 localhost，否则摄像头会被浏览器禁用
- 低端手机识别帧率会低一些，但游戏不受影响（会自动平滑）

## 可选调试参数

| 参数 | 作用 |
| --- | --- |
| `?demo=1` | 不用摄像头，自动演示一局（做预览/截图用） |
| `?demo=result` | 直接查看结果页 |
| `?demo=calib` | 查看校准页 |
| `?demo=error` | 查看出错提示页 |
| `?cdn=1` | 人脸库和模型改从 unpkg CDN 加载（走公网隧道演示时用；加载失败会自动回退本地文件） |
| `?nofx=1` | 关闭界面动画（也尊重系统的“减少动态效果”设置） |

## 第三方组件

- [face-api.js](https://github.com/vladmandic/face-api) © Vladimir Mandic，MIT License
- TensorFlow.js（face-api.js 打包内含），Apache-2.0 License
- 人脸模型来自 face-api.js 项目的 `model/` 目录（TinyFaceDetector + 68 点 Tiny 关键点）
