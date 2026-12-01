# Toonflow 插件库

适配 **Toonflow 2.0.12**。登录有仓库权限的 GitHub 账号后，可下载全部插件或逐个安装。

**[下载全部插件](../../releases/download/v1.0.0/toonflow-node-library.zip)** · [下载设计版单页](index.html) · [版本与文件校验](../../releases/tag/v1.0.0)

| 节点 | 用途 | 下载 |
| :--- | :--- | :--- |
| **三宫格生成** · v1.0.0 | 一张正、侧、背商品图。接入人物模型后可生成试穿。 | [下载](../../releases/download/v1.0.0/tryOnNode.umd.js) |
| **人物模型** · v1.0.0 | 25 张人物参考图，可接入试穿或生图节点。 | [下载](../../releases/download/v1.0.0/personModelNode.umd.js) |
| **电商技能** · v1.2.0 | 选择案例，在画布展开成组的提示词和生图节点。 | [下载](../../releases/download/v1.0.0/ecommerceSkillNode.umd.js) |
| **H3 视频反推** · v1.2.0 | 逐镜提取首帧和提示词，展开换装工作流。 | [下载](../../releases/download/v1.0.0/h3VideoReverseNode.umd.js) |
| **合并视频** · v1.0.1 | 拖动调整片段顺序，本地合并成 MP4。 | [下载](../../releases/download/v1.0.0/h3ShotMergeNode.umd.js) |
| **深度动作捕捉** · v1.1.1 | 本地提取 480p 或 720p 黑白深度视频。 | [插件](../../releases/download/v1.0.0/depthMotionNode.umd.js) · [运行文件](../../releases/download/v1.0.0/depth-motion-runtime.zip) |

## 安装

1. 打开 Toonflow 的「插件市场 → 已安装 → 安装本地插件」，选择下载的 `.umd.js` 文件。
2. 若安装深度动作捕捉，把解压后的 `depth-motion-v1` 文件夹放到 Toonflow 数据目录的 `assets` 中。
3. 打开项目画布，从「添加节点」查找插件。使用 H3 换装工作流时，同时安装「合并视频」。

设计版单页可保存为 HTML 后用浏览器打开。首次下载需要登录 GitHub，访问权限由仓库管理。
