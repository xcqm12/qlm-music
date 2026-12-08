# 七零喵 x 星海 聚合音源 · 整合版

[![版本](https://img.shields.io/badge/version-v2.8.0-blue.svg)](./netease-official-source.js)
[![Release](https://img.shields.io/github/v/release/xcqm12/qlm-music.svg)](https://github.com/xcqm12/qlm-music/releases)
[![License](https://img.shields.io/badge/license-GPL--3.0-green.svg)](LICENSE)

> 基于 NeteaseCloudMusicApiEnhanced 官方接口、结合星海音乐源的聚合音源整合版

## 简介

本项目是**结合星海的聚合音源整合版**。发行文件以网易云官方接口（api.qlm.org.cn）为第一优先，官方链路未命中时自动切换星海渠道（星海后端聚合 / GD音乐台），一个脚本覆盖 `wy / tx / kw / kg / mg / qs` 六个平台，开箱即用，**已做 ES5 语法降级与旧引擎兼容层**。两份发行文件二选一导入：

- `netease-official-source.js` — **超强混淆**（控制流平坦化 + 自保护 + 字符串调用变换 + RC4/Base64 随机密钥混合编码 + 全局名改写），桌面 / 手机（Android 10+）用，体积大、逆向成本高
- `netease-official-source-car-v2.8.0.js` — **车机兼容档**（同一份 v2.8.0 源码，关闭控制流平坦化与自保护），弱 CPU 车机 / 旧版 WebView 加载更快更稳，推荐车机用户使用；旧版 `netease-official-source-car-v2.7.0.js`（v2.7.0）、`netease-official-source-car-v2.6.0.js`（v2.6.0）、`netease-official-source-car-v2.5.0.js`（v2.5.0）与 `netease-official-source-car.js`（v2.4.0）为存档

另保留全聚合降级链版 `qlm-v1.1.0-integrated.js`（七零喵全系音源 + 星海，18+1 处理器），供需要多后端聚合的用户选用。

## 功能特性

- **官方五级降级** - `/song/url/v1` → 服务端解灰 → 客户端下载链路 → 旧版码率接口 → 灰色歌曲解锁，逐级自动切换
- **星海全平台兜底** - 官方链路失败后自动切换星海渠道，后端主备域名自动切换
- **酷我后端直取** - 音质兜底、短链签名、加密解密全部在星海服务端完成（v3.2.18 起不再本地直连）
- **酷我加密无损中继** - 后端返回带 `ekey` 的加密链接时，自动改写为 `https://api.bbsmc.org.cn/?url=…&ekey=…` 流式解密播放；普通未加密链接原样直连，零额外延迟
- **旧引擎兼容** - ES5 语法降级 + 内建兼容层（不改写全局对象），旧版 WebView 可正常解析
- **星海域名已更换（v3.2.23）** - 旧 zddyr 系域名被注册局封禁，自有 API 全面改用 `yy.kxwa.top`，网络失败或 5xx 时自动重试
- **新版 LX 兼容** - 兼容 `lx.currentScriptInfo` 与对象形态的 `lx.env`，UA 不再拼出 [object Object]
- **星海后端聚合** - 支持网易/QQ/酷我/酷狗/咪咕/**汽水音乐**
- **X-Token/X-Client 认证** - 支持星海签名认证机制
- **智能匹配** - 歌名/歌手智能匹配，songId 缺失时自动搜索补全
- **试听检测** - 自动识别试听片段并降级重试
- **缓存管理** - URL 缓存 + LRU 机制，提升响应速度
- **音质全等级映射** - standard → jymaster 全等级映射至接口 level/br 参数
- **稳定请求** - 15s 超时，失败自动重试并绕过服务端 2 分钟缓存
- **自动更新** - 内置版本检查和更新提示（全聚合版）

## 支持平台与音质

| 平台 | 应用内音质 | 说明 |
|------|-----------|------|
| 网易云 (wy) | 128k / 320k / flac / flac24bit | 官方接口优先，星海兜底 |
| QQ音乐 (tx) | 128k / 192k / 320k / flac / hires / atmos / master | 星海渠道 |
| 酷我 (kw) | 128k / 320k / flac | 星海后端直取；加密链接经 api.bbsmc.org.cn 中继解密 |
| 酷狗 (kg) | 128k / 320k / flac / hires / atmos / master | 星海渠道 |
| 咪咕 (mg) | 128k / 320k / flac | 星海渠道 |
| 汽水 (qs) | 128k / 320k / flac / spatial / hires | 星海渠道 |

> 应用实际可选音质由 LX Music 按平台过滤（网易云源固定为 `128k / 320k / flac / flac24bit`）。

## 降级链

### 独立整合版 `netease-official-source.js`（v2.8.0）

```
网易云 (wy):
  /song/url/v1 (level) → /song/url/v1?unblock=true (服务端解灰)
  → /song/download/url/v1 (免费歌曲最高 Hi-Res) → /song/url (码率自动降级)
  → /song/url/match (灰色歌曲解锁)
  → 星海备用: CHKSZ(可选) → 星海后端聚合 → GD音乐台

酷我 (kw):  星海后端聚合（服务端完成签名/解密）
QQ (tx):    CHKSZ(可选) → 星海后端聚合
酷狗/咪咕:  星海后端聚合
汽水 (qs):  星海后端聚合（抖音流）
```

### 全聚合版 `qlm-v1.1.0-integrated.js`

按优先级顺序执行，任一音源成功即停止：

| 优先级 | 音源 | 支持平台 |
|--------|------|----------|
| 0 | **酷我本地**（直连） | 酷我 |
| 0 | GD音乐台 | QQ/网易/酷我/酷狗/咪咕 |
| 1 | CHKSZ（api.chksz.com 网易+QQ） | 网易云、QQ音乐 |
| 2-6 | 肥猫、小熊猫、梓澄公益、無名、六音 | QQ/网易/酷我/酷狗/咪咕 |
| 7 | 星海主（yy.kxwa.top，v3.2.23 域名已更换） | QQ/网易/酷我/酷狗/咪咕 |
| 7.5 | **星海后端**（含汽水音乐） | 网易/QQ/酷我/酷狗/咪咕/汽水 |
| 8-10 | 长青SVIP、念心SVIP、溯音 | QQ/网易/酷我/酷狗/咪咕 |
| 11-12 | ikun、野草、fish | 多平台 |
| 13-15 | qorg、wyqlm、网易云官方 | 网易云 |
| 16 | 汽水VIP | 咪咕 |
| 兜底 | 星海备用 → GD备用 → 试听片段 | — |

## 使用方法

### 安装

1. 下载 `netease-official-source.js`（桌面 / 手机推荐）或 `netease-official-source-car-v2.8.0.js`（**车机 / 旧版 WebView 推荐**），
   或 `qlm-v1.1.0-integrated.js`，或从
   [Releases](https://github.com/xcqm12/qlm-music/releases) 下载整包
   `qlm-music-all-v2.8.0.zip`（全部音源文件）
2. 打开 LX Music 应用
3. 进入设置 -> 音源设置 -> 自定义源
4. 导入下载的 JS 文件并启用
5. 可导入多个自定义源并切换，同一时间仅一个生效

### 配置说明

脚本内置了智能配置，无需手动修改。如需自定义，可修改以下配置项：

```javascript
// CHKSZ 配置（api.chksz.com 接口需要 apikey，为空时该渠道自动跳过）
CHKSZ_CONFIG: { apikey: '' },

// 酷我加密链接解密中继（默认已启用 api.bbsmc.org.cn；置空则加密链接原样返回，可能无法播放）
KW_DECRYPT_PROXY: { url: 'https://api.bbsmc.org.cn/', allowEncryptedLossless: true },

// 超时配置
TIMEOUT: 15000,  // 请求超时时间 (15秒)
```

## 技术特点

### 兼容性处理

- **严格模式兼容** - 使用 `globalThis` 兼容严格模式
- **Polyfill 支持** - 内置 `URLSearchParams` 等 Polyfill
- **多环境适配** - 支持 LX Music 移动端和桌面端

### 稳定性优化

- **错误处理** - 完善的 try-catch 错误处理，全链路错误信息合并上报
- **超时控制** - 所有网络请求都有超时控制
- **顺序降级** - 逐级降级避免竞态，主备域名自动切换
- **缓存防抖** - 时间戳参数绕过服务端缓存

## 文件说明

```
.
├── netease-official-source.js             # 聚合整合版主文件（v2.8.0，超强混淆，桌面/手机 Android 10+）
├── netease-official-source-car-v2.8.0.js  # 车机兼容版（v2.8.0，兼容档混淆，旧 WebView 推荐）
├── netease-official-source-car-v2.7.0.js  # 车机兼容版 v2.7.0（历史存档）
├── netease-official-source-car-v2.6.0.js  # 车机兼容版 v2.6.0（历史存档）
├── netease-official-source-car-v2.5.0.js  # 车机兼容版 v2.5.0（历史存档）
├── netease-official-source-car.js         # 车机兼容版 v2.4.0（历史存档）
├── build-es5.js                     # ES5 兼容构建脚本（改明文源后重新生成车机版）
├── qlm-v1.1.0-integrated.js         # 全聚合降级链版（七零喵全系 + 星海）
├── qlm-v1.0.0-integrated.js      # 上一整合版本
├── qlm-v7.x / v9.0.0 系列        # 七零喵历史版本存档
├── qlm-fix-*.js / *ultimate*     # 历史修复版存档
├── README.md                     # 本文件
├── LICENSE                       # 许可证
└── .github/FUNDING.yml           # 赞助配置
```

## 更新日志

### netease-official-source.js v2.8.0（2026-12-08）

- **【必须更新】同步星海 v3.2.23：自有 API 域名全面更换**——旧域名 `yy1.zddyr.top` / `yy.zddyr.top` 已被注册局封禁（连接失败），中间层 `zrcdy.dpdns.org` 同步弃用，全部统一为 **`yy.kxwa.top`**；不更新到本版将无法使用星海备用链路与酷我/QQ/酷狗/咪咕/汽水取链
- **更新内置 Cookie**：MUSIC_U 登录态轮换为 `000CCB20…`，同步换新 `__csrf` / JSESSIONID-WYYY / WM_NI / WM_NIKE / `_iuqxldmzr_` 等会话键，实网验证 `/song/url/v1` 正常返回无损且无试听标记
- **启动自检去重**：三级域名合并为同一域名后，连通性自检自动去重，只探测一次，旧车机启动更快
- **超强混淆 + 每构建随机密钥**：RC4 + Base64 混合编码，同一份源码两次构建产物 SHA256 不同；主文件约 472KB
- **车机兼容版新文件名** [`netease-official-source-car-v2.8.0.js`](./netease-official-source-car-v2.8.0.js)：同源 v2.8.0，兼容档混淆（关 CFF / 自保护），体积约 196KB；旧 [`netease-official-source-car-v2.7.0.js`](./netease-official-source-car-v2.7.0.js) 转为存档

### netease-official-source.js v2.7.0（2026-12-05）

- **新增酷我加密无损中继 [`https://api.bbsmc.org.cn/`](https://api.bbsmc.org.cn/)**：星海后端返回带 `ekey` 的加密链接时，自动改写为 `https://api.bbsmc.org.cn/?url=<加密URL>&ekey=<ekey>`，由中继流式解密（首次访问边下边播，解密后缓存 1 小时，支持拖动进度条）；普通未加密链接保持直连，不经过中继、零额外延迟
- **更新内置 Cookie 会话键**：轮换 JSESSIONID-WYYY / WM_NI / WM_NIKE / __csrf / gdxidpyhxdE 等会话字段（MUSIC_U 登录态不变），实网验证 `/song/url/v1` 正常返回无损且无试听标记
- **混淆维持超强档 + 每构建随机密钥**：RC4 + Base64 混合编码，同一份源码两次构建产物 SHA256 不同；主文件约 463KB
- **车机兼容版新文件名** [`netease-official-source-car-v2.7.0.js`](./netease-official-source-car-v2.7.0.js)：同源 v2.7.0，兼容档混淆（关 CFF / 自保护），体积约 203KB，弱 CPU 车机与旧版 WebView 加载更快更稳；旧 [`netease-official-source-car-v2.6.0.js`](./netease-official-source-car-v2.6.0.js) 转为存档

### netease-official-source.js v2.6.0（2026-11-28）

- **同步星海 v3.2.22**：星海自有域名升级为**主/中/备三级回退**（`yy1.zddyr.top` → 中间层 `zrcdy.dpdns.org` → `yy.zddyr.top`），网络错误 / 无响应 / 5xx 时逐级换域名重试；服务器令牌获取同样走三级链路
- **QQ 音乐降级提示**：QQ 取链失败时明确提示"部分时段不可用（上游接口收紧），会尽量维持；建议优先使用网易云 / 酷狗 / 酷我 / 咪咕"，避免误判脚本失效
- **启动自检扩至三域名**：连通性自检探测主/中/备自有域名（仍不探第三方接口，不阻塞初始化）
- **更新内置 Cookie 会话键**：轮换 JSESSIONID-WYYY / WM_NI / WM_NIKE，清理重复 `__csrf`（MUSIC_U 登录态保持 0040C803…）
- **混淆升级（Android 10+ / 桌面 / 新手机用超强档）**：新增**字符串调用变换**与**全局名改写**，字符串数组升级为 **RC4 + Base64 混合编码**（每条字符串随机选编码，RC4 密钥每次构建随机生成——同一份源码两次构建产物字节完全不同）——控制流平坦化 0.75 + 自保护 + 3 层字符串包装器 + 索引偏移 + 字符串拆分 + 数字表达式化 + 六边形标识符，体积约 464KB
  > 说明：整包"随机密钥自解密壳"（Base64+eval 装载器）在 lx-music 移动端沙箱不可用（preload 显式禁 eval/Function），故采用上述沙箱安全的混合编码方案
- **车机兼容版新文件名** [`netease-official-source-car-v2.6.0.js`](./netease-official-source-car-v2.6.0.js)：同源 v2.6.0，兼容档混淆——关闭控制流平坦化与自保护，保留 RC4 字符串加密、死代码注入、字符串拆分、索引偏移、2 层函数包装器与全局名改写，体积约 198KB，弱 CPU 车机与旧版 WebView 加载更快更稳；旧 [`netease-official-source-car-v2.5.0.js`](./netease-official-source-car-v2.5.0.js) 转为存档
- **发布正式版整包** [Release v2.6.0](https://github.com/xcqm12/qlm-music/releases/tag/v2.6.0)（仓库全量 zip，含全部音源文件）

### netease-official-source.js v2.5.0（2026-11-17）

- **同步星海 v3.2.20**：新增启动域名连通性自检（只探主/备 API 域名，状态与耗时写入日志，不阻塞初始化），更新服务不可用（网络失败或 5xx）时提示手动查看更新
- **更新内置 Cookie 登录态**：轮换 MUSIC_U（0040C803…）及 JSESSIONID / WM_NI / WM_NIKE / gdxidpyhdxE 等会话键，新增 timing_user_id
- **日志安全化**：内建 LOG 封装，受限沙箱缺失 console 时静默，避免启动即报错
- **商用级超强混淆**：控制流平坦化 0.75 + 自保护 + 3 层字符串包装器 + 索引偏移 + 字符串拆分 + 数字表达式化 + 六边形标识符（仍为 ES5 语法，体积 464KB）
- **车机兼容版改用新文件名** [`netease-official-source-car-v2.5.0.js`](./netease-official-source-car-v2.5.0.js)：同源、兼容档混淆（关 CFF / 自保护），体积约 202KB，旧车机加载更快更稳

### netease-official-source.js v2.4.0（2026-11-14）

- **更新内置 Cookie 登录态**（MUSIC_U 保持不变，轮换 JSESSIONID / WM_NI / WM_NIKE 等会话键）
- **同步星海 v3.2.19**：新增备用域名 `yy.zddyr.top`，主域 `yy1.zddyr.top` 网络失败或 5xx 时自动回退；令牌获取同样走主备回退
- **兼容新版 LX**：版本号优先取 `lx.currentScriptInfo.version`，`lx.env` 同时支持字符串与对象形态，修复 UA 中出现 `[object Object]` 的问题
- **混淆升级为超强档**：控制流平坦化 0.75 + 自保护 + 3 层字符串包装器 + 索引偏移 + 字符串拆分 + 数字表达式化 + 六边形标识符（仍为 ES5 语法）
- 注意：自保护模式下请勿格式化或二次修改发行文件，否则会自毁；车机如需更快启动可自行用 `build-es5.js` 产出后按兼容档混淆
- **新增车机兼容版发行文件 [`netease-official-source-car.js`](./netease-official-source-car.js)**：同一份 v2.4.0 源码，按「兼容档」混淆——关闭控制流平坦化与自保护，保留 RC4 字符串加密、字符串拆分、索引偏移、函数包装器等强度；体积约为超强档一半（198KB / 401KB），弱 CPU 车机与旧版 WebView 首次加载明显更快更稳

### netease-official-source.js v2.3.0（2026-11-10）

- **修复车机无法加载自定义音源**：源码此前含 `async/await`、`let/const`、箭头函数等 ES2015+ 语法，车机端旧 WebView（Chromium 37~60）解析失败导致整份脚本加载不出来；现所有发行文件均为 ES5 语法
- 移除对 `Set` / `Map` 的依赖，改用普通对象（省去旧引擎的 polyfill 负担）
- 新增内建兼容层：`Object.assign` / `Object.entries` 缺失时使用局部实现，**不改写任何全局对象**（避免沙箱冻结内建对象时报错）
- 混淆改为「兼容档」：保留 RC4 字符串加密、字符串拆分、索引偏移、函数包装器等强度，关闭控制流平坦化与自保护——这两项在弱 CPU 车机与受限沙箱中易导致加载慢或失败
- 附 `build-es5.js` 构建脚本，后续更新可一键重新产出 ES5 版本

### netease-official-source.js v2.2.0（2026-11-08）

- **同步星海 v3.2.17 / v3.2.18**：星海后端改为服务端签发 X-Token 鉴权、仅主域名
- **酷我修复**：统一走星海后端取链（音质兜底、短链签名、加密解密在服务端完成），移除本地直连模块，修复部分歌曲取链失败
- 酷我音质最高只留无损：上游 master/hires 与 flac 实为同一文件（16bit/44.1kHz）
- 更新内置 Cookie 登录态

### netease-official-source.js v2.0.0（2026-10-17）

- **结合星海**：官方链路失败后自动切换星海渠道（酷我本地直连 / 星海后端聚合主备域名自动切换 / GD音乐台）
- 官方降级链升级为**五级**：新增 `unblock` 服务端解灰与 `/song/download/url/v1` 客户端下载链路（免费歌曲最高 Hi-Res）
- 平台声明扩展至 `wy / tx / kw / kg / mg / qs` 六平台
- 接口对齐 NeteaseCloudMusicApiEnhanced 最新文档（试听判定、时间戳缓存绕过等）

### netease-official-source.js v1.0.0（2026-10-15）

- 新增网易云官方独立音源（混淆发行版），基于 NeteaseCloudMusicApiEnhanced（api.qlm.org.cn）
- 三级降级获取播放地址，支持灰色歌曲解锁、歌名解析兜底与试听检测
- 发布正式版整包 [Release v1.1.0](https://github.com/xcqm12/qlm-music/releases/tag/v1.1.0)

### v1.1.0-integrated

- 同步星海 v3.2.15：新增**酷我本地直连**模块
- 新增星海后端聚合（含汽水音乐支持）
- 新增 X-Token/X-Client 签名认证
- CHKSZ 迁移至新接口 `api.chksz.com`（网易 + QQ），旧 `api.chksz.top` 已下线
- 星海切换双域名：`yy.zddyr.top`（主）/ `zrcdy.dpdns.org`（备）

### v1.0.0-integrated

- 整合星海 v3.2.6 与七零喵 v9.0.9
- 修复严格模式、URLSearchParams Polyfill、请求超时与非 JSON 响应解析问题
- 所有音源可用，顺序执行避免竞态

## 链接

- GitHub: https://github.com/xcqm12/qlm-music
- Releases: https://github.com/xcqm12/qlm-music/releases
- 网易云接口文档: https://api.qlm.org.cn/docs
- 星海: https://yy.kxwa.top/ （v3.2.23 起统一域名；旧 zddyr 系域名已被注册局封禁）

## 免责声明

本软件仅供学习交流使用，严禁用于商业用途。使用本软件所产生的一切后果由使用者自行承担，开发者不承担任何法律责任。

## 许可证

本项目采用 GPL-3.0 许可证，详见 [LICENSE](./LICENSE) 文件。

---

© 2026 七零喵团队 & 星海
