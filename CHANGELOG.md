# Changelog / 更新日志

All notable changes to CCNVR are documented here.

这里记录 CCNVR 的所有重要更新。

## [1.2.59] - 2026-11-23

- 新增 发布飞牛 fnOS 原生应用，支持在 x86_64 飞牛设备上手动安装 .fpk，无需 Docker — Added a native Feiniu fnOS app for x86_64 devices, installed manually as an `.fpk` without Docker
- 新增 飞牛版内置 CCAI 视频分析、MediaServer 和 ffmpeg，由飞牛应用中心统一管理启停与升级 — Added CCAI, MediaServer and ffmpeg to the fnOS package while fnOS App Center manages its lifecycle and upgrades
- 新增 接入小米/米家摄像头，支持二维码登录、云台、双向对讲和分辨率切换 — Added Xiaomi / Mi Home camera support with QR login, PTZ, two-way audio and resolution switching
- 新增 AI 分析支持陌生人事件生命周期、结构化人脸证据、烟火检测和按目标跟踪的区域入侵告警 — Added stranger incident lifecycles, structured face evidence, fire/smoke detection and per-track intrusion alarms to AI analysis
- 新增 GB28181 级联支持目录订阅、录像回放、录像下载、通道共享和测试连接 — Added catalog subscription, recording playback/download, channel sharing and connection tests to GB28181 cascade
- 优化 改善 H.265 浏览器播放、WebAssembly 自动回退、HLS-TS 录像兼容和直播音频清晰度 — Improved H.265 browser playback, automatic WebAssembly fallback, HLS-TS recording compatibility and live audio clarity
- 优化 改善小米设备在线状态、编辑、取流稳定性和双向对讲音频质量 — Improved Xiaomi online status, editing, stream ingestion and two-way audio quality
- 优化 更新多分屏、告警详情、设备卡片和首页加载页面的交互体验 — Refined multi-view, alarm details, device cards and the web loading experience

## [1.2.0] - 2026-11-05

- 新增 集成可选 AI 视频分析能力，支持多路 RTSP 通道、人员入侵检测、画面变化检测、共享推理、硬件解码和可选 NVIDIA GPU 加速 — Added optional AI video analysis now supports multiple RTSP channels, person-intrusion detection, scene-change detection, shared inference, hardware decoding, and optional NVIDIA GPU acceleration
- 新增 设置中心增加 AI 分析配置，可按通道分别启停人员入侵和画面变化检测，并提供运行状态与资源概览 — Added aI analysis settings are available in Settings, with separate per-channel controls for person intrusion and scene change plus runtime and resource overviews
- 新增 添加摄像头向导支持录像方案配置，并在 AI 分析已启用时继续配置通道分析规则 — Added the add-camera wizard can configure a recording plan and continues to channel analysis rules when AI analysis is enabled
- 新增 统一告警中心支持 AI、GB28181 和 ONVIF 告警，可从告警列表直接跳转到对应录像位置 — Added the unified alarm center now includes AI, GB28181, and ONVIF alarms, with a direct playback action for each alarm
- 新增 平台录像时间轴可显示 AI 和摄像机告警区间，支持悬浮查看快照、按时间聚合告警和使用不同颜色区分类型 — Added the platform playback timeline displays AI and camera alarm ranges with snapshot hover cards, time-based alarm aggregation, and type-specific colors
- 优化 修复 AI 任务停止或服务中断时结束事件可能丢失、告警长期显示为进行中的问题 — Improved aI event completion is more reliable, preventing alarms from remaining active after a task stops or the service is interrupted
- 优化 GB28181 告警使用设备上报时间，并在录像时间轴中按瞬时告警准确显示 — Improved gB28181 alarms now use the device-reported time and appear accurately as instant alarms on the playback timeline
- 优化 精简 Windows AI 运行依赖并降低分析服务的 CPU 和内存占用 — Improved windows AI runtime dependencies were reduced, and analysis CPU and memory usage were lowered

## [1.1.1] - 2026-11-04

- 新增 卡存录像播放与下载支持独立角色权限，可分别控制设备录像回放和导出，不影响平台录像权限 — Added SD-card playback and download now have separate role permissions, so device recording playback and export can be controlled independently from platform recordings
- 新增 国标设备直播页增加卡存录像入口，可直接切换到设备录像时间轴 — Added live view for GB28181 devices now includes a direct SD-card recording entry
- 优化 平台录像时间轴改用录像分片的真实时间，跨重连、空档和跨天时也能显示对应日期时间 — Improved platform playback now uses the actual timestamps of recording segments, keeping the correct date and time across reconnects, gaps, and day boundaries
- 修复 拖动或切换录像时间轴时，播放头可能先回弹再跳到目标位置的问题 — Fixed the playback cursor could briefly jump back before moving to the selected recording time
- 修复 新浏览器打开下载中心时会自动下载已有完成的录像，现在只自动保存本浏览器发起的待下载任务 — Fixed opening the download center in a new browser could automatically download previously completed recordings; only pending downloads initiated in that browser are now auto-saved
- 修复 父设备已不存在的历史孤儿通道会显示成异常设备且无法删除的问题 — Fixed legacy channels without a parent device could appear as broken devices and could not be deleted
- 修复 打开管理页面时下载中心初始化异常可能导致侧边栏加载失败的问题 — Fixed download-center initialization could fail while loading the management interface and prevent the sidebar from rendering

## [1.1.0] - 2026-11-03

- 新增 支持查看和回放设备本地卡存录像，可按日期和时间段选择录像 — Added view and play recordings stored locally on supported devices by date and time range
- 新增 支持下载设备录像，并在全局下载中心查看进度、取消任务和保存文件 — Added download device recordings and track progress, cancel tasks, or save completed files from a global download center
- 新增 支持设备录像倍速播放，以及设备录像、平台录像和实时画面之间切换 — Added play device recordings at different speeds and switch between device recordings, platform recordings, and live video
- 新增 国标设备支持语音对讲（需要设备本身支持） — Added two-way voice talk for supported GB28181 devices
- 优化 重新设计录像计划分配：未分配通道移到左侧，每个计划使用独立可展开卡片 — Improved redesigned recording-plan assignment with unassigned channels on the left and expandable cards for each plan
- 优化 多分屏和录像计划拖拽使用真实通道卡片与视频缩略图，并提升投放区域识别灵敏度 — Improved multi-view and recording-plan drag previews now use real channel cards and video thumbnails, with more responsive drop targets
- 优化 统一抽屉面板的遮罩、圆角、间距和标题样式 — Improved unified drawer masks, rounded corners, spacing, and title styles
- 优化 改进设备录像查询、播放和下载流程，提升连续使用时的稳定性 — Improved more reliable device-recording search, playback, and download workflows
- 优化 加强媒体文件和录像访问保护 — Improved stronger access protection for media files and recordings
- 修复 修复部分国标摄像头 H.264 直播播放不稳定的问题 — Fixed unstable H.264 live playback on some GB28181 cameras
- 修复 修复部分国标设备接入、注册和在线状态识别异常 — Fixed registration and online-status issues affecting some GB28181 devices
- 修复 修复离线通道预览可能影响服务稳定运行的问题 — Fixed offline channel previews could affect service stability
- 修复 修复录像清理时可能误删事件录像的问题 — Fixed recording cleanup could remove event clips in some cases
- 修复 修复没有录像的日期仍自动跳到其他时间点的问题 — Fixed dates without recordings could unexpectedly jump to another time

## [1.0.5] - 2026-10-30

- 新增 Docker / Compose 部署支持，提供在线/离线安装包、持久化存储与只读加固配置 — Added docker / Compose deployment support with online/offline packages, persistent storage and read-only hardening
- 新增 Docker 版本的全局更新提示：登录后检查新版本，并给出对应系统的镜像升级步骤 — Added global update prompt for Docker deployments: check for updates after login and show OS-specific image upgrade steps
- 新增 Docker 包内置升级脚本，支持 Linux / Windows 主机一键升级 — Added docker packages include upgrade scripts for Linux / Windows hosts
- 新增 网页快照缓存，减少重复抓图等待并提升预览加载速度 — Added web snapshot cache to reduce repeated capture waits and improve preview loading
- 优化 设备卡片悬停显示样式支持配置，改善多设备浏览体验 — Improved configurable card hover reveal style for easier multi-device browsing
- 优化 Docker 包固定镜像版本并加入健康检查，升级和离线部署更稳定 — Improved docker packages pin image versions and include health checks for stable upgrades and offline deployment
- 修复 媒体服务器重启后，RTMP 推流通道可能被错误标记为离线的问题 — Fixed rTMP push channels could be incorrectly marked offline after the media server restarted

## [1.0.4] - 2026-10-28

- 新增 系统在线升级：检查更新、下载进度、签名校验、一键升级并自动重启 — Added built-in online upgrade: update check, download progress, signature verification, one-click upgrade and automatic restart
- 新增 标准安装包可直接用于手动升级，不再区分 OTA 包与安装包 — The standard installation package can now be used for manual updates; no separate OTA package is needed
- 优化 版本更新源切换到 Cloudflare 全球加速，海外访问更快 — Moved the update source to Cloudflare's global network for faster access from overseas
- 优化 在线升级包仅包含程序与网页，体积约 17MB — The online upgrade package only contains the program and web UI (about 17MB)
- 修复 更新源未配置或不可达时提示不明确的问题 — Fixed unclear errors when the update source is unset or unreachable

## [1.0.2] - 2026-10-25

- 新增 电视墙多分屏：支持 4/6/9/16/32 分屏和异型布局，可拖拽换位、关闭单格、云台控制 — Added multi-view video wall with 4/6/9/16/32 and irregular layouts, drag-to-swap, per-pane close and PTZ control
- 新增 ONVIF 告警接入：支持移动侦测、区域入侵、绊线、遮挡、视频丢失、报警输入等事件 — Added ONVIF alarms for motion, intrusion, tripwire, tamper, video loss and alarm input events
- 新增 统一告警中心：国标与 ONVIF 告警集中展示，支持来源、类型筛选和详情查看 — Added a unified alarm center for GB28181 and ONVIF alarms, with source/type filters and detail view
- 新增 界面设置：分屏顶部信息条常亮、画面拉伸填充 — Added interface settings for always-visible multi-view top bar and stretched video fill
- 优化 多分屏在顶部导航下的布局、设备树和全屏体验 — Improved multi-view layout under top navigation, channel list and fullscreen behavior
- 修复 国标告警偶发不入库、通道信息缺失的问题 — Fixed intermittent GB28181 alarm persistence and missing channel information

## [1.0.1] - 2026-10-22

- 新增 用户角色权限管理和摄像头分配 — Added user roles and permissions, with per-user camera assignment
- 新增 录像视频快照 — Added video snapshots for recordings
- 修复 部分视频播放卡顿问题 — Fixed playback stuttering for some videos
- 修复 ONVIF 设备状态异常 — Fixed incorrect ONVIF device status
- 优化 部分直播流畅度 — Improved smoothness for some live streams
- 优化 网页手机端支持 — Improved mobile web support
- 优化 日志输出，减少冗余日志 — Improved log output and reduced redundant logs

## [1.0.0] - 2026-10-18

- 新增 RTSP、ONVIF、GB28181、RTMP 协议支持 — Added support for RTSP, ONVIF, GB28181 and RTMP
- 新增 HTTP-FLV、WS-FLV、WebRTC 直播分发 — Added live streaming over HTTP-FLV, WS-FLV and WebRTC
- 新增 录像回放、录像下载、录像管理 — Added recording playback, download and management
- 新增 系统资源监控、系统日志、系统配置 — Added system resource monitoring, system logs and system configuration
- 新增 GB28181 告警、ONVIF 设备云台控制、GB28181 设备云台控制 — Added GB28181 alarms, ONVIF PTZ control and GB28181 PTZ control
- 新增 H.265 支持，兼容 Web H.265 解码 — Added H.265 support, including in-browser H.265 decoding
