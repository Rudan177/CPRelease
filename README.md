# ConcertPlay (CPD)

ConcertPlay 是一个本地优先的跨平台音乐播放与下载客户端，支持 Linux / Android / Web（Windows 版随后续版本提供）。

- **应用名**：ConcertPlay
- **简称**：CPD
- **开发者**：ByRUDAN
- **当前版本**：`0.2.0`（`0.2.0:01-BS74`）

## 功能

- 单曲：粘贴链接或搜索，识别封面与标题后直接播放或下载；搜索支持歌曲 / 专辑 / 歌手切换
- 歌单：导入网易云 / QQ 音乐歌单，或新建 ConcertPlay 自建歌单；支持改名、简介、自定义封面与移除曲目，外部歌单可整单转为自建歌单；支持全部歌单备份导出与导入（封面随备份迁移）；新增歌曲置顶，歌曲侧滑可直接加入歌单或删除；支持从设备导入本地音乐（可整文件夹批量导入）并放入「本地音乐」歌单
- 播放：队列、随机、循环、音量、音质选择；在线音频边播边加载，切换音质会重新解析；高码率解析失败自动降档；可选听歌缓存（手动开启、可设上限）；「关于」内置检查更新与彩蛋；Android 可选是否与其他应用同时播放（关闭时独占声音）；播控面板从底部迷你条展开；歌词模式内嵌在播放面板：标题与歌手上下排布、空间不足可滚动，Apple Music 式远近模糊与纵深滚动，支持自动滚动与点击跳转；横屏直接进入歌词，点背景进入沉浸模式（或开启自动沉浸，3 秒后自动收起底部控件）；底部按钮可横竖屏分别勾选排序，并可加入读取本地标签的「歌曲信息」；导入的本地音乐与下载歌曲可直接读取同目录 `.lrc` 歌词
- 下载：进行中 / 已完成 / 失败统计、下载历史（最近 500 条）、终端日志面板；失败自动重试（最多 3 次）；歌单 / 专辑可下载到独立子文件夹
- 元数据：写入 MP3（ID3v2.3）与 FLAC（Vorbis Comment）标签，支持内嵌封面 / 歌词
- 设置：主题、主色、色彩风格、解析网关（内置默认值，开箱即用）、本地网关（端口 / 局域网访问 / 访问密钥）、下载目录
- 快捷键：桌面端 `Ctrl/⌘ + 1..4` 切换单曲 / 歌单 / 下载 / 设置

### 音源支持

| 音源 | 链接解析 | 搜索 | 歌单 |
|---|:---:|:---:|:---:|
| 网易云音乐 | ✅ | ✅ | ✅ |
| QQ 音乐 | ✅ | ✅ | ✅ |
| 酷我 / 酷狗 / 咪咕 / 汽水 / B 站 | ✅ | — | — |
| 直链 | ✅ | — | — |

> 在线播放与下载依赖内置解析网关；桌面端打开「本地网关」后，浏览器与局域网设备也可借用这台电脑的网关密钥。

## 当前版本产物（v0.2.0）

安装包统一发布在 [Releases](https://github.com/Rudan177/CPRelease/releases/latest)，仓库不再提交二进制文件。

| 平台 | 文件 | 安装方式 |
|---|---|---|
| Linux | `concertplay_0.2.0_amd64.deb` | `sudo apt install ./concertplay_0.2.0_amd64.deb` |
| Linux | `ConcertPlay-0.2.0-x86_64.AppImage` | `chmod +x ConcertPlay-0.2.0-x86_64.AppImage && ./ConcertPlay-0.2.0-x86_64.AppImage` |
| Android | `ConcertPlay-0.2.0-arm64-v8a.apk` | `adb install -r ConcertPlay-0.2.0-arm64-v8a.apk` |
| Android | `ConcertPlay-0.2.0-universal.apk`（通用，含全部 ABI） | `adb install -r ConcertPlay-0.2.0-universal.apk` |
| Web | [rudan177.github.io/CPRelease](https://rudan177.github.io/CPRelease/) | 浏览器直接打开 |

> 已知问题：0.1.44 起 Android 签名证书发生变更，仍在使用 0.1.43 及更早版本的用户暂时无法直接覆盖升级到新版。请勿卸载应用（卸载会丢失本地数据），请等待后续兼容版本。

> Linux 播放依赖系统 `libmpv`（Debian/Ubuntu：`sudo apt install libmpv2`）。

### Web 与局域网使用

1. 在桌面端「设置 → 本地网关」开启本地网关，按需打开「允许局域网访问」，可设置访问密钥。
2. 同一台电脑的浏览器：网关地址填写 `127.0.0.1:端口`，密钥与设置一致（会自动按 http 访问）。
3. 手机 / 平板：直接打开 `http://电脑IP:端口` 使用页面，网关地址填写同一地址即可，无需处理跨域。
4. 若浏览器询问「本地网络 / 设备上的应用」权限，需要选择允许；也可以直接打开 `http://127.0.0.1:端口/` 使用同源页面。

## 应用内更新

设置页「更新」会读取仓库根目录的 [`version.json`](./version.json) 与最新 Release：

- 有新版本时展示更新日志，可直接下载当前平台对应的安装包
- Android 按 ABI 选择 APK，下载完成后拉起系统安装程序
- Linux 优先下载 AppImage（缺失时回退 DEB），下载后自动赋予可执行权限并可在文件管理器中定位
- 下载进度实时显示，失败会保留可重试提示

## 本版更新

详见 [`CHANGELOG.md`](./CHANGELOG.md)

## 校验

```
b15c85f9488a1c5b5d80bec817cbf98cadcd16225103cf3bda3c1af0e73ace27  concertplay_0.2.0_amd64.deb
c07bf478761e6481c2c9b4b4cdd2c66ea77aa87fe0f6b16467cb10840c14c30b  ConcertPlay-0.2.0-x86_64.AppImage
17c471430399fbede2ea1107f7eb0639b4c77ab0c9082c2944e2a71cdc9dc53c  ConcertPlay-0.2.0-universal.apk
f00ebc845e2d626e0a55cbd3637685f2ce04e11b57cedbdc6238cc275cea93e8  ConcertPlay-0.2.0-arm64-v8a.apk
```

校验命令：`sha256sum -c`（Linux）/ `Get-FileHash`（Windows）

## 合规说明

- 本应用仅用于个人学习与研究，请遵守当地法律法规、平台条款，支持正版音乐。
- 应用不提供任何 DRM 解密能力；网关返回加密音频时会中止下载并提示。
- 解析网关配置完全存储在本机，不上传。
