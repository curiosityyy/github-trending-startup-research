# Startup Radar

把产品发布、技术社区、投资主题、GitHub 趋势和真实用户差评交叉验证，寻找值得测试的创业机会。

## Website

线上地址：<https://35-90-72-78.sslip.io/startup-radar/>

本地开发：

```bash
npm install
npm run dev
```

生产构建：

```bash
npm run build
```

当前机器使用只监听回环地址的静态服务，并由 Caddy 在 `/startup-radar/` 路径对外转发。部署文件位于 [`deploy/`](deploy/)。

## Daily automation

`startup-radar-update.timer` 每天在北京时间 09:15 后的五分钟窗口内运行。任务在隔离 worktree 中研究并更新完整数据页、机会页和当日报告；只有允许文件白名单、数据校验、前端构建、Git 推送和 HTTP 健康检查全部成功后才切换线上版本。

检查定时器：

```bash
systemctl status startup-radar-update.timer
journalctl -u startup-radar-update.service
```

## Reports

- [2027-01-02 Startup Radar 创业机会日报](docs/startup_radar_2027-01-02_zh.md)
- [2026-12-31 Startup Radar 创业机会日报](docs/startup_radar_2026-12-31_zh.md)
- [2026-12-30 Startup Radar 创业机会日报](docs/startup_radar_2026-12-30_zh.md)
- [2026-12-29 Startup Radar 创业机会日报](docs/startup_radar_2026-12-29_zh.md)
- [2026-12-28 Startup Radar 创业机会日报](docs/startup_radar_2026-12-28_zh.md)
- [2026-12-27 Startup Radar 创业机会日报](docs/startup_radar_2026-12-27_zh.md)
- [2026-12-26 Startup Radar 创业机会日报](docs/startup_radar_2026-12-26_zh.md)
- [2026-12-25 Startup Radar 创业机会日报](docs/startup_radar_2026-12-25_zh.md)
- [2026-12-24 Startup Radar 创业机会日报](docs/startup_radar_2026-12-24_zh.md)
- [2026-12-22 Startup Radar 创业机会日报](docs/startup_radar_2026-12-22_zh.md)
- [2026-12-20 Startup Radar 创业机会日报](docs/startup_radar_2026-12-20_zh.md)
- [2026-12-19 Startup Radar 创业机会日报](docs/startup_radar_2026-12-19_zh.md)
- [2026-12-17 Startup Radar 创业机会日报](docs/startup_radar_2026-12-17_zh.md)
- [2026-12-16 Startup Radar 创业机会日报](docs/startup_radar_2026-12-16_zh.md)
- [2026-12-15 Startup Radar 创业机会日报](docs/startup_radar_2026-12-15_zh.md)
- [2026-12-11 Startup Radar 创业机会日报](docs/startup_radar_2026-12-11_zh.md)
- [2026-12-10 Startup Radar 创业机会日报](docs/startup_radar_2026-12-10_zh.md)
- [2026-12-09 Startup Radar 创业机会日报](docs/startup_radar_2026-12-09_zh.md)
- [2026-12-08 Startup Radar 创业机会日报](docs/startup_radar_2026-12-08_zh.md)
- [2026-12-07 Startup Radar 创业机会日报](docs/startup_radar_2026-12-07_zh.md)
- [2026-12-06 Startup Radar 创业机会日报](docs/startup_radar_2026-12-06_zh.md)
- [2026-12-04 Startup Radar 创业机会日报](docs/startup_radar_2026-12-04_zh.md)
- [2026-12-03 Startup Radar 创业机会日报](docs/startup_radar_2026-12-03_zh.md)
- [2026-12-01 Startup Radar 创业机会日报](docs/startup_radar_2026-12-01_zh.md)
- [2026-11-29 Startup Radar 创业机会日报](docs/startup_radar_2026-11-29_zh.md)
- [2026-11-28 Startup Radar 创业机会日报](docs/startup_radar_2026-11-28_zh.md)
- [2026-11-26 Startup Radar 创业机会日报](docs/startup_radar_2026-11-26_zh.md)
- [2026-11-24 Startup Radar 创业机会日报](docs/startup_radar_2026-11-24_zh.md)
- [2026-11-23 Startup Radar 创业机会日报](docs/startup_radar_2026-11-23_zh.md)
- [2026-11-22 Startup Radar 创业机会日报](docs/startup_radar_2026-11-22_zh.md)
- [2026-11-21 Startup Radar 创业机会日报](docs/startup_radar_2026-11-21_zh.md)
- [2026-11-20 Startup Radar 创业机会日报](docs/startup_radar_2026-11-20_zh.md)
- [2026-11-18 Startup Radar 创业机会日报](docs/startup_radar_2026-11-18_zh.md)
- [2026-11-17 Startup Radar 创业机会日报](docs/startup_radar_2026-11-17_zh.md)
- [2026-11-16 Startup Radar 创业机会日报](docs/startup_radar_2026-11-16_zh.md)
- [2026-11-11 Startup Radar 创业机会日报](docs/startup_radar_2026-11-11_zh.md)
- [2026-11-10 Startup Radar 创业机会日报](docs/startup_radar_2026-11-10_zh.md)
- [2026-11-09 Startup Radar 创业机会日报](docs/startup_radar_2026-11-09_zh.md)
- [2026-11-08 Startup Radar 创业机会日报](docs/startup_radar_2026-11-08_zh.md)
- [2026-11-06 Startup Radar 创业机会日报](docs/startup_radar_2026-11-06_zh.md)
- [2026-11-04 Startup Radar 创业机会日报](docs/startup_radar_2026-11-04_zh.md)
- [2026-11-03 Startup Radar 创业机会日报](docs/startup_radar_2026-11-03_zh.md)
- [2026-11-02 Startup Radar 创业机会日报](docs/startup_radar_2026-11-02_zh.md)
- [2026-11-01 Startup Radar 创业机会日报](docs/startup_radar_2026-11-01_zh.md)
- [2026-10-31 Startup Radar 创业机会日报](docs/startup_radar_2026-10-31_zh.md)
- [2026-10-30 Startup Radar 创业机会日报](docs/startup_radar_2026-10-30_zh.md)
- [2026-10-29 Startup Radar 创业机会日报](docs/startup_radar_2026-10-29_zh.md)
- [2026-10-28 Startup Radar 创业机会日报](docs/startup_radar_2026-10-28_zh.md)
- [2026-10-27 Startup Radar 创业机会日报](docs/startup_radar_2026-10-27_zh.md)
- [2026-10-26 Startup Radar 创业机会日报](docs/startup_radar_2026-10-26_zh.md)
- [2026-10-25 Startup Radar 创业机会日报](docs/startup_radar_2026-10-25_zh.md)
- [2026-10-24 Startup Radar 创业机会日报](docs/startup_radar_2026-10-24_zh.md)
- [2026-10-23 Startup Radar 创业机会日报](docs/startup_radar_2026-10-23_zh.md)
- [2026-10-22 Startup Radar 创业机会日报](docs/startup_radar_2026-10-22_zh.md)
- [2026-10-21 Startup Radar 创业机会日报](docs/startup_radar_2026-10-21_zh.md)
- [2026-10-20 Startup Radar 创业机会日报](docs/startup_radar_2026-10-20_zh.md)
- [2026-10-18 Startup Radar 创业机会日报](docs/startup_radar_2026-10-18_zh.md)
- [2026-10-17 Startup Radar 创业机会日报](docs/startup_radar_2026-10-17_zh.md)
- [2026-10-16 Startup Radar 创业机会日报](docs/startup_radar_2026-10-16_zh.md)
- [2026-10-15 Startup Radar 创业机会日报](docs/startup_radar_2026-10-15_zh.md)
- [2026-10-14 Startup Radar 创业机会日报](docs/startup_radar_2026-10-14_zh.md)
- [2026-10-13 Startup Radar 创业机会日报](docs/startup_radar_2026-10-13_zh.md)
- [2026-10-12 Startup Radar 创业机会日报](docs/startup_radar_2026-10-12_zh.md)
- [2026-10-11 Startup Radar 创业机会日报](docs/startup_radar_2026-10-11_zh.md)
- [2026-10-10 Startup Radar 创业机会日报](docs/startup_radar_2026-10-10_zh.md)
- [2026-10-09 Startup Radar 创业机会日报](docs/startup_radar_2026-10-09_zh.md)
- [2026-10-08 Startup Radar 创业机会日报](docs/startup_radar_2026-10-08_zh.md)
- [2026-10-07 Startup Radar 创业机会日报](docs/startup_radar_2026-10-07_zh.md)
- [2026-10-06 Startup Radar 创业机会日报](docs/startup_radar_2026-10-06_zh.md)
- [2026-10-05 Startup Radar 创业机会日报](docs/startup_radar_2026-10-05_zh.md)
- [2026-10-04 Startup Radar 创业机会日报](docs/startup_radar_2026-10-04_zh.md)
- [2026-10-03 Startup Radar 创业机会日报](docs/startup_radar_2026-10-03_zh.md)
- [2026-10-02 Startup Radar 创业机会日报](docs/startup_radar_2026-10-02_zh.md)
- [2026-10-01 Startup Radar 创业机会日报](docs/startup_radar_2026-10-01_zh.md)
- [2026-09-30 Startup Radar 创业机会日报](docs/startup_radar_2026-09-30_zh.md)
- [2026-09-29 Startup Radar 创业机会日报](docs/startup_radar_2026-09-29_zh.md)
- [2026-09-28 Startup Radar 创业机会日报](docs/startup_radar_2026-09-28_zh.md)
- [2026-09-27 Startup Radar 创业机会日报](docs/startup_radar_2026-09-27_zh.md)
- [2026-09-26 Startup Radar 创业机会日报](docs/startup_radar_2026-09-26_zh.md)
- [2026-09-25 Startup Radar 创业机会日报](docs/startup_radar_2026-09-25_zh.md)
- [2026-09-24 Startup Radar 创业机会日报](docs/startup_radar_2026-09-24_zh.md)
- [2026-09-23 Startup Radar 创业机会日报](docs/startup_radar_2026-09-23_zh.md)
- [2026-09-22 Startup Radar 创业机会日报](docs/startup_radar_2026-09-22_zh.md)
- [2026-09-21 Startup Radar 创业机会日报](docs/startup_radar_2026-09-21_zh.md)
- [2026-09-20 Startup Radar 创业机会日报](docs/startup_radar_2026-09-20_zh.md)
- [2026-09-18 Startup Radar 创业机会日报](docs/startup_radar_2026-09-18_zh.md)
- [2026-09-17 Startup Radar 创业机会日报](docs/startup_radar_2026-09-17_zh.md)
- [2026-09-16 Startup Radar 创业机会日报](docs/startup_radar_2026-09-16_zh.md)
- [2026-09-15 Startup Radar 创业机会日报](docs/startup_radar_2026-09-15_zh.md)
- [2026-09-07 Startup Radar 创业机会日报](docs/startup_radar_2026-09-07_zh.md)
- [2026-09-06 Startup Radar 创业机会日报](docs/startup_radar_2026-09-06_zh.md)
- [2026-09-03 Startup Radar 创业机会日报](docs/startup_radar_2026-09-03_zh.md)
- [2026-09-01 Startup Radar 创业机会日报](docs/startup_radar_2026-09-01_zh.md)
- [2026-08-31 Startup Radar 创业机会日报](docs/startup_radar_2026-08-31_zh.md)
- [2026-08-28 Startup Radar 创业机会日报](docs/startup_radar_2026-08-28_zh.md)
- [Startup Radar 研究方法](docs/startup_radar_method_zh.md)
- [2026-08-28 GitHub Trending 创业灵感日报](docs/github_trending_startup_report_2026-08-28_zh.md)
- [2026-08-26 GitHub Trending 创业灵感报告](docs/github_trending_startup_report_2026-08-26_zh.md)
