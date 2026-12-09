# Dimensional Drawing — 项目概览

[English](README.en.md) | [日本語](README.ja.md) | [한국어](README.ko.md) | **简体中文**

本页是项目概览，不是完整翻译。详细命令与当前行为请以链接的主要文档为准。

Dimensional Drawing 包含两个智能体技能，用于把 UI 组件转换为带尺寸的技术图纸，并制作图纸动画。本仓库是 [enesozturk/dimensional-drawing](https://github.com/enesozturk/dimensional-drawing) 的分支。

## 主要内容

- 以单色图纸、变量和带标注的视图描述内边距、间隙、圆角、图层与页面位置。
- 可参考源文件、Storybook、URL 或截图；无法确认的尺寸保留为 `[TBD]`。
- 动画技能处理已完成的图纸，可使用 Claude Motion，也提供 Playwright 与 ffmpeg 的无界面渲染路径。

## 开始使用

请先阅读 [主 README](../../README.md) 并查看 HTML 示例，再选择图纸或动画流程。[无界面适配器指南](../../skills/dimensional-drawing-motion/adapters/headless/README.md) 说明了 Node.js 18 及以上、ffmpeg、依赖安装与渲染命令。

## 支持范围与限制

- 图纸侧重组件结构，刻意省略具体文案；不得编造未知尺寸。
- 上游 README 记录了 Claude Motion 与无界面路径，其他动画库标为未测试。原 MIT 许可证与作者署名保持有效。

## 常见问题

### 可以根据截图制作图纸吗？

可以把截图作为参考，但无法从图中确定的尺寸必须保留为未知，不能当作实测结果。

### 输出视频必须使用 Claude 吗？

仓库还提供使用 Playwright、Chromium 和 ffmpeg 的无界面适配器。它是独立的渲染路径，请按其专用说明配置。

## 相关文档

- [README](../../README.md)
- [Drawing skill](../../skills/dimensional-drawing/SKILL.md)
- [Motion skill](../../skills/dimensional-drawing-motion/SKILL.md)
- [Headless renderer](../../skills/dimensional-drawing-motion/adapters/headless/README.md)
- [Examples](../../skills/dimensional-drawing/examples)
- [License](../../LICENSE)
