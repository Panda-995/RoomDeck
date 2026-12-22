# RoomDeck

**给现实中的一个房间，再开一个数字房间。**

朋友来家里聚餐，大家拍的照片散在各自的手机里。用 NAS 开一个 RoomDeck 房间，来的人扫码就能传照片，主持人挑几张放到电视上轮播。散场前把内容打包带走，房间到期后自动清理。

[English](README.en.md) · [NAS 部署](docs/NAS.md) · [服务器部署](docs/DEPLOYMENT.md) · [投屏配置](docs/SCREEN-SHARING.md) · [更新日志](CHANGELOG.md)

## 第一次开房间

1. **主持人建房。** 设置保留期限、人数和容量，按需开启投票、游戏等功能。把二维码或六位房间码发给现场的人，访客填个昵称就能加入，不需要注册。
2. **访客分享内容。** 手机上传照片和文件，也可以发便签、贴链接、开匿名投票。上传中断后可以续传，刷新页面后需重新选择原文件。
3. **电视打开只读大屏。** 主持人在手机或电脑上给照片点「加入上屏」，再把「现场大屏」切到「照片轮播」。**加入上屏只代表可以展示，不会切换当前模式。** 要显示文字，选「便签与链接」；要看票数，选「投票」并指定具体投票。
4. **散场前导出 ZIP。** 下载并检查导出包和校验清单，别把临时房间当作长期相册。

| 主持人控制台 | 手机端投票 | 手机端游戏 |
| :---: | :---: | :---: |
| <img src="docs/screenshots/ui-after/host.png" alt="主持人控制台" width="378"> | <img src="docs/screenshots/ui-after/guest.png" alt="访客在手机上投票" width="207"> | <img src="docs/screenshots/ui-after/games-mobile.png" alt="手机端游戏列表" width="207"> |

## 部署：选一种即可

两种方式都使用 `ghcr.io/panda-995/roomdeck:latest`，支持 Linux amd64 和 arm64。需要 Docker Compose v2，且支持 `service_completed_successfully`。

### NAS 容器管理器

下载 [NAS 部署包](https://github.com/Panda-995/RoomDeck/releases/download/nas-deploy-20260913/RoomDeck-NAS.zip)（[SHA256](https://github.com/Panda-995/RoomDeck/releases/download/nas-deploy-20260913/RoomDeck-NAS-SHA256SUMS.txt)）并解压，或单独下载 [compose.nas.yaml](compose.nas.yaml)。

把 `ROOMDECK_MEDIA_IP` 改成 NAS 的局域网 IP，例如 `192.168.31.20`。在容器管理器中将整份文件作为一个 Compose 项目导入并启动，不要拆成三个独立容器。新安装无需额外创建 `.env` 或手动生成密钥。

### 命令行

将仓库根目录的 [compose.yaml](compose.yaml) 保存到单独的目录，在该目录执行：

```sh
docker compose pull
docker compose up -d
docker compose logs roomdeck
```

使用域名时，启动前把 [.env.example](.env.example) 复制为 `.env`，将 `BASE_URL` 设为访客能打开的完整地址。局域网直接用服务器 IP，不要把 `localhost` 发给其他人。

### 首次登录与检查

打开 `http://服务器IP:8080`，从 `roomdeck` 服务日志中复制 **First-run setup token**，在网页上设置管理员用户名和至少 12 位的密码。令牌用过一次就失效，无需发给访客。

| 现象 | 怎么处理 |
| --- | --- |
| `media-init` 显示已退出 | 退出码为 0 表示初始化完成。`roomdeck` 和 `livekit` 应保持运行。 |
| 手机能上传照片，但无法共享屏幕 | 先检查 HTTPS、浏览器权限和媒体 IP。默认网页用 TCP 8080，媒体还需检查 TCP 7881、UDP 7882 和 UDP 3478。只反代网页不一定能投屏，详见[投屏配置](docs/SCREEN-SHARING.md)。 |
| 更新或迁移后要保留房间 | 操作前先停服，备份业务数据卷 `roomdeck-data` 和媒体配置卷 `roomdeck-media-config`。标准 Compose 也可用 `ROOMDECK_DATA_PATH=./data` 映射业务数据；已有数据请按[迁移说明](docs/DEPLOYMENT.md)复制后再切换。 |

## 房间里还能做什么

- **轮流投屏**：成员排队共享屏幕，其他人和现场大屏可以同时观看，主持人可以终止共享。表情、弹幕与断线恢复见[互动说明](docs/FEATURES-2026-09.md)。
- **一起玩游戏**：打开[谁是卧底或骰子猜点数](docs/GAMES.md)，也可以在「游戏 → 画板 / 你画我猜」共同作画、保存 PNG，或开一局 2 至 12 人的限时猜画。
- **分工主持**：按职责授予[协同主持权限](docs/BOARD-AND-COHOSTS.md)，让其他人帮忙带游戏。主持人也可以更换邀请、移出成员、暂停上传或临时让大屏黑屏。
- **切换语言**：界面支持简体中文和英语，自动识别浏览器语言并记住手动选择。

## 使用限制

- **照片**：JPEG、PNG、WebP 支持预览，预览图会去除元数据。原件可能保留拍摄位置，默认关闭原件下载。HEIC 和视频可以作为文件分享，不提供 HEIC 预览或视频转码。
- **投票**：支持单选、多选、隐藏结果和修改选票。匿名投票按浏览器会话去重，不核验真实身份。
- **容量**：当前为单实例开发版，最多 100 个房间，每房最多 2,000 条内容。每房默认 2 GB、50 人，容量和人数可调整。更多限制见[实现状态](docs/IMPLEMENTATION.md)。

## 本地开发

需要 Go 1.27.1、Node.js 22.22.2 或兼容版本：

```sh
cd web
npm ci
npm run build
cd ..
go run ./cmd/roomdeck
```

默认访问 `http://localhost:8080`，数据存储在 `./data`。验证命令和浏览器测试见[开发与测试](docs/DEVELOPMENT.md)。
原生开发需额外启动 LiveKit 并配置媒体环境变量才能投屏，其他功能可独立运行。

## 界面与源码

当前正式界面采用暖白与深绿色的轻简风格。新版实机截图及改版前后对照可打开 [界面预览](docs/ui-preview.html)，设计规范见 [DESIGN.md](DESIGN.md)，检查与验证记录见 [UI / UX 改版记录](docs/UI-UX-AUDIT.md)。

界面包含导航、弹窗、卡片与状态反馈动效，可观看 [桌面与手机录屏](docs/ui-motion.html)。

正式源码位于 `cmd/`、`internal/`、`web/`。`prototype/` 和 `previews/` 是此前的静态设计预览，含演示数据，**不是正式业务程序**。另见[设计文档](docs/RoomDeck-开发设计文档.md)和[互动功能预览](docs/features-preview.html)。

## 示例照片来源

通过 Unsplash images 服务获取，用于设计示例。正式上线应替换为自己的活动照片，并核查使用条件。

- https://images.unsplash.com/photo-1528605248644-14dd04022da1
- https://images.unsplash.com/photo-1511795409834-ef04bbd61622
- https://images.unsplash.com/photo-1414235077428-338989a2e8c0
- https://images.unsplash.com/photo-1555939594-58d7cb561ad1

二维码为 https://roomdeck.example/join/7K3PM9 的真实编码，仅示范版式，不是有效活动入口。


## 许可证

本项目采用 [AGPL-3.0](LICENSE) 开源协议。

---

## Support | 支持

如果这个项目对你有帮助，欢迎赞赏支持！

<p align="center">
  <img src=".github/赞赏码.png" width="200" alt="赞赏码">
  <br>
  <sub>赞赏码</sub>
</p>
