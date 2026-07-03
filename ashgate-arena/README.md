# Ashgate Arena

![Ashgate Arena](cover.png)

> 像素竞技场 ACT 战斗 Demo。玩家在圆形竞技场中移动、闪避、攻击，并在局间通过端侧模型驱动主持人反馈和奖励流程。

## 下载试玩

| 平台 | 下载 |
|------|------|
| Windows 64 位 | [前往 Release 下载分卷包](https://github.com/ThFoolL/DemoPlay/releases/tag/ashgate-arena-v0.1) |

本版本包含完整端侧模型运行环境，包体较大。GitHub 单个 Release 资产有大小限制，因此运行包拆为多个分卷文件。

## 使用方式

1. 在 Release 页面下载全部 `ashgate-arena-v0.1-win64-full.tar.part01` 到 `part04`。
2. 同时下载 `merge_and_extract.bat`。
3. 把所有分卷和脚本放在同一个目录，双击 `merge_and_extract.bat`。
4. 解压完成后，进入 `AshgateArena_ReleasePackage`，双击 `启动游戏.bat`。

`启动游戏.bat` 会自动拉起包内 Ollama 服务，并使用包内模型运行游戏。

## 文件校验

Release 中提供 `SHA256SUMS.txt`，用于校验分卷文件完整性。

## 版本

- `ashgate-arena-v0.1`：报名用 Release 版，包含游戏本体、端侧模型和一键启动脚本。
