# ds-remotion-dashboard

DSH 插件：**Remotion 动画模版库收集工作台**。在 DSH 内跑通一条 5 步流水线，把一条视频沉淀为可复用的 Remotion 模版。

```
素材收集 → AI 解析 → AI 确认 → 人工确认 → 沉淀（源码 + README + 预览 MP4）
```

## 功能

- **素材收集看板**：粘贴 YouTube / 抖音 / 小红书链接导入素材（按 URL 去重）。
- **工作流进度**：每条素材在 5 步流水线中的状态与失败原因，可一键解析+确认、重试、删除。
- **人工确认工作台**：展示关键帧 + AI 解析（风格/动画形式/内容标签）+ AI 可行性结论，支持通过 / 驳回 / 编辑标签与说明。
- **模版预览**：内嵌播放 `preview.mp4`，展示模版元数据与 README。

## 依赖

- 外部工具：`yt-dlp`、`ffmpeg`（`brew install yt-dlp ffmpeg`）。
- 渲染复用同工作区 `remotion-demo` 已安装的 Remotion CLI（v4.0.541），不重复安装。
- AI 解析/确认复用 DSH 宿主已配置的模型（视觉模型不可用时自动降级为文本 + 规则兜底）。

## 安装（开发态 link 安装）

在本仓库根目录运行：

```bash
dsh plugin --profile desktop add "link:$(pwd -P)"
```

安装后重启 DSH Desktop，左侧栏出现「Remotion 模版库」入口。

## 配置

在 `~/.dsh/profiles/desktop/cordis.patch.yml` 里可覆盖默认配置。下面的目录是示例，请换成自己机器上的实际路径。

```yaml
- id: ds-remotion-dashboard
  name: 'ds-remotion-dashboard'
  config:
    dataDir: '/path/to/dashboard-data'
    templateDir: '/path/to/ai-remotion-template'
    remotionDir: '/path/to/remotion-demo'
    frameIntervalSec: 1.5
    maxFrames: 6
    cookiesFromBrowser: 'chrome'
    youtubeApiKey: '' # 可选：YouTube Data API v3
    # provider: 'YOUR_DSH_PROVIDER'
    # model: 'YOUR_DSH_MODEL'
```

## 模型怎么换

解析和确认优先使用 DSH 模型选择器选中的模型。切换默认模型可直接在 DSH Desktop 操作。

直连模型用于兜底解析、AI 代码生成和校准。要在自己的环境中使用直连，请按服务商文档替换以下三个值，并加到上面同一个 `config:` 下。示例域名不能直接使用，真实密钥只保存在本机，不要提交到仓库。

```yaml
    llmModel: 'YOUR_MODEL_ID'
    llmBaseURL: 'https://api.example.com/v1'
    llmApiKey: 'YOUR_API_KEY'
```

改完配置后**重启 DSH Desktop** 生效。

## 沉淀产物

通过人工确认后，在 `templateDir/<template-name>/` 生成：

```
<template-name>/
├── src/index.ts          # registerRoot
├── src/Root.tsx
├── src/Composition.tsx   # 可复用动画组件（defaultProps 可换标题/配色）
├── remotion.config.ts
├── tsconfig.json
├── package.json
├── preview.mp4           # 渲染产物
└── README.md
```

生成成功后，插件会在 `templateDir` 对应的 Git 仓库创建本地提交。使用前请确认目标仓库和提交身份。

## 架构

详见 [ARCHITECTURE.md](./ARCHITECTURE.md)。

## 测试

```bash
node --test test/*.test.js
```
