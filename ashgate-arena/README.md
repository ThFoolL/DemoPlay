# Ashgate Arena

![Ashgate Arena](cover.png)

> 像素竞技场 ACT 战斗 Demo。玩家在圆形竞技场中移动、闪避、攻击，并在局间通过端侧模型驱动主持人反馈和奖励流程。

## 下载试玩

| 版本 | 平台 | 下载 | 说明 |
|------|------|------|------|
| 在线模型版（推荐） | Windows 64 位 | [下载 zip](https://github.com/ThFoolL/DemoPlay/releases/download/ashgate-arena-v0.1/ashgate-arena-v0.1-win64-online.zip) | 包体较小，首次运行时通过 Ollama 下载模型 |
| 完整离线版 | Windows 64 位 | [前往 Release 下载分卷包](https://github.com/ThFoolL/DemoPlay/releases/tag/ashgate-arena-v0.1) | 包含游戏本体、Ollama runtime 和模型，包体较大 |

## 在线模型版使用方式

1. 下载并解压 `ashgate-arena-v0.1-win64-online.zip`。
2. 首次运行先双击 `setup_model.bat`。
3. 如果本机未安装 Ollama，脚本会打开 Ollama Windows 下载页；安装完成后重新运行 `setup_model.bat`。
4. 模型下载完成后，双击 `启动游戏.bat`。

在线模型版会使用本机 Ollama 默认地址 `127.0.0.1:11434`，并下载 `qwen3.5:4b`。

## 完整离线版使用方式

1. 在 Release 页面下载全部 `ashgate-arena-v0.1-win64-full.tar.part01` 到 `part04`。
2. 同时下载 `merge_and_extract.bat`。
3. 把所有分卷和脚本放在同一个目录，双击 `merge_and_extract.bat`。
4. 解压完成后，进入 `AshgateArena_ReleasePackage`，双击 `启动游戏.bat`。

完整离线版会自动拉起包内 Ollama 服务，并使用包内模型运行游戏。

## 文件校验

完整离线版 Release 中提供 `SHA256SUMS.txt`，用于校验分卷文件完整性。

## 版本

- `ashgate-arena-v0.1`：报名用 Release 版。
