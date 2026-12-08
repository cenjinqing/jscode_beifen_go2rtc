# 备份备注

> 本文件由备份流程添加，仅记录来源、用途与当前审计状态，不代表安全审计结论。

## 基本信息

| 项目 | 内容 |
|---|---|
| 上游仓库 | https://github.com/AlexxIT/go2rtc |
| 备份仓库 | https://github.com/cenjinqing/jscode_beifen_go2rtc |
| 关系 | fork，默认分支 master |
| 许可证 | MIT |
| 星标 | 14,852（2026-12-09 查询） |
| 仓库体积 | 约 18.7 MB |

## 审计状态

**尚未进行后门 / 恶意代码审查**，当前仅为原样备份。使用前建议先做一次静态审查，重点看依赖、外发域名、启动钩子与遥测上报。

## 用途与要点

- 摄像头流媒体网关：把 RTSP/RTMP/ONVIF 流转成 WebRTC/HLS/MJPEG 等浏览器可播格式，几乎零配置。
- 常与 Home Assistant 配合；远程访问需再叠加 frp 或 cloudflared

## 与上游同步

本仓库是 fork，可在 GitHub 页面点击 **Sync fork** 拉取上游更新；本地同步：

```bash
git remote add upstream https://github.com/AlexxIT/go2rtc.git
git fetch upstream && git merge upstream/master
```
