<h1 align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/brand/ccnvr-logo-dark.png">
    <img src="assets/brand/ccnvr-logo.png" alt="CCNVR" >
  </picture>
  <br>
  ccnvr
</h1>

<p align="center">
  <strong>轻量级自托管网络录像机（NVR），支持 ONVIF / RTSP / RTMP / GB28181 接入。</strong><br>
  实时预览 · 录像回放 · 云台控制 · WebRTC / FLV · H.265
</p>

<p align="center">
  <a href="https://ccnvr.com">官网</a> ·
  <a href="https://demo.ccnvr.com">在线演示</a> ·
  <a href="https://ccnvr.com/docs/getting-started">文档</a> ·
  <a href="https://github.com/ccnvr/ccnvr/releases/latest">下载</a> ·
  <a href="https://github.com/ccnvr/ccnvr/issues">问题反馈</a>
</p>

<p align="center">
  <a href="https://github.com/ccnvr/ccnvr/releases/latest"><img src="https://img.shields.io/github/v/release/ccnvr/ccnvr?style=flat-square&label=release&color=0b7bd6" alt="最新版本"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-proprietary-6b7280?style=flat-square" alt="授权"></a>
  <img src="https://img.shields.io/badge/platform-Windows%20%7C%20Linux%20%7C%20Docker%20%7C%20fnOS-0b7bd6?style=flat-square" alt="支持平台">
</p>

<p align="center">
  <a href="README.md">English</a> · <strong>简体中文</strong>
</p>

---

CCNVR 是一套开箱即用的自托管网络录像机，面向中小型场景。一个安装包内含服务端、网页控制台、流媒体服务和静态 ffmpeg，不需要插件、云账号或额外部署流媒体服务器。

本仓库只发布安装包；CCNVR 为闭源软件，不提供源代码。

![CCNVR 系统架构](assets/architecture_zh.png)

## 在线演示

| 地址                     | 账号         | 密码         |
| ------------------------ | ------------ | ------------ |
| <https://demo.ccnvr.com> | `ccnvr_user` | `ccnvr_user` |

多人共用环境，请不要修改密码或删除设备，部分功能隐藏可自行安装。

## 功能特性

|                |                                                   |
| -------------- | ------------------------------------------------- |
| **协议接入**   | RTSP、ONVIF、RTMP 推流、GB28181                   |
| **网页播放**   | WebRTC、HTTP-FLV、WS-FLV，免插件、毫秒级延迟      |
| **录像**       | 连续录像 / 事件录像、按周计划、按计划设置保留天数 |
| **回放**       | 时间轴回放、录像下载、存储清理                    |
| **云台**       | ONVIF 与 GB28181                                  |
| **编码**       | H.264 / H.265，支持浏览器内 H.265 解码            |
| **报警与事件** | GB28181 报警、AI 事件、抓图、Webhook              |
| **权限**       | 多用户、角色、按通道授权                          |
| **部署**       | Windows、Linux、Docker、飞牛 fnOS 原生应用（x86_64） |

## 界面截图

**实时预览** —— 视频、码流信息和播放地址同屏显示。

![实时预览](assets/screenshots/live.jpg)

| **设备列表** | **录像回放** |
| --- | --- |
| ![设备列表](assets/screenshots/device.jpg) | ![录像回放](assets/screenshots/record.jpg) |
| 实时缩略图与录像状态 | 时间轴回放与录像下载 |

## 快速开始

首次访问进入初始化向导：设置语言、网络参数、产品名称和管理员密码。默认账号 `admin` / `admin`，默认密码不允许保留。

### Windows

1. 从 [Releases](https://github.com/ccnvr/ccnvr/releases/latest) 下载 `ccnvr-windows-amd64-<version>.zip` 并解压。
2. 双击 **`start.bat`**，在防火墙提示中点击允许。
3. 打开 <http://localhost:16188>。停止用 **`stop.bat`**。

### Linux

```bash
tar -xzf ccnvr-linux-amd64-*.tar.gz
cd ccnvr-linux-amd64
./start.sh                 # 后台启动，并打印访问地址
sudo ./start.sh service    # 可选：安装 systemd 服务，开机自启
```

停止用 `./stop.sh`。默认端口都在 1024 以上，`./start.sh` 不需要 root。

### Docker

Linux 生产环境推荐 host 网络 + 单个 `/data` 持久化卷：

```bash
docker run -d --name ccnvr --restart unless-stopped \
  --network host \
  -e TZ=Asia/Shanghai \
  -e CCNVR_SIP_HOST=<内网或公网IP> \
  -e CCNVR_MEDIA_SDPIP=<内网或公网IP> \
  -v ccnvr-data:/data \
  -v /srv/ccnvr/records:/data/records \
  ccnvr/ccnvr:latest
```

- `/data` 存放配置、数据库、机器码、授权和日志，必须挂载。
- 容器内以非 root 用户运行，用 `PUID` / `PGID` 对齐录像目录属主。
- host 网络下 GB28181 SIP/RTP 与 ONVIF 发现开箱即用；需要在防火墙拒绝 16198（内部媒体 API）。
- 不使用 host 网络时，映射 16188/tcp、15060/tcp+udp、31100-31200/tcp+udp；ONVIF 发现与 WebRTC 建议使用 host 网络。
- 升级方式即替换镜像：停容器、备份 `/data`、拉取新 tag、重新启动。

### 飞牛 fnOS（x86_64）

从 v1.2.59 起，CCNVR 支持飞牛 fnOS 原生安装。安装包内置 CCAI 视频分析，无需 Docker。

1. 在[官网下载页](https://ccnvr.com/zh-Hans/down)选择 **fnOS**，下载 `ccnvr-v<版本>-x86.fpk`。
2. 在飞牛桌面打开 **应用中心 → 手动安装**，上传 `.fpk` 文件。
3. 安装完成后，从飞牛桌面打开 **CCNVR**，按首次初始化向导完成设置。

通过飞牛**应用中心**启动和停止 CCNVR。升级时下载新版 `.fpk`，再通过**应用中心**安装。飞牛原生版关闭了 CCNVR 页面内的自升级功能。

[查看飞牛完整安装指南](https://ccnvr.com/zh-Hans/docs/getting-started#fnos-deployment)

## 端口

| 端口                  | 用途                                  |
| --------------------- | ------------------------------------- |
| 16188                 | 网页控制台和 API —— **必需**          |
| 15060                 | GB28181 SIP —— TCP + UDP              |
| 31100–31200           | GB28181 媒体 —— TCP + UDP             |
| 25540 / 19350 / 31300 | 可选 RTSP / RTMP / WebRTC —— 默认关闭 |
| 16198                 | 内部媒体 API —— **严禁对外暴露**      |

云服务器上，除主机防火墙外还要在云厂商安全组放行。

## 技术支持

|                    |                                                                                            |
| ------------------ | ------------------------------------------------------------------------------------------ |
| 缺陷反馈与功能建议 | [GitHub Issues](https://github.com/ccnvr/ccnvr/issues)                                     |
| 商业授权与 OEM     | [联系页面](https://ccnvr.com/docs/contact)                                                 |
| 安全漏洞           | [私密安全公告](https://github.com/ccnvr/ccnvr/security/advisories/new)，不要提交公开 Issue |

也可以直接扫码联系我们：

| 微信                            | WhatsApp                             |
| ------------------------------- | ------------------------------------ |
| ![微信](assets/wechat.png)      | ![WhatsApp](assets/whatsapp.png)     |

---

<p align="center">
  <sub>© 2026 CCNVR. 保留所有权利，授权条款见 <a href="LICENSE">LICENSE</a>。</sub>
</p>
