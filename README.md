# Toonflow 插件库

适配 **Toonflow 2.0.12**。登录有仓库权限的 GitHub 账号后，可下载全部插件或逐个安装。

**[下载全部插件](https://github.com/KIspar/toonflow-node-library/releases/download/v1.0.0/toonflow-node-library.zip)** · [下载设计版单页](https://github.com/KIspar/toonflow-node-library/releases/download/v1.0.0/toonflow-plugin-guide.html) · [版本与文件校验](https://github.com/KIspar/toonflow-node-library/releases/tag/v1.0.0)

| 节点 | 用途 | 下载 |
| :--- | :--- | :--- |
| **三宫格生成** · v1.0.0 | 一张正、侧、背商品图。接入人物模型后可生成试穿。 | [下载](https://github.com/KIspar/toonflow-node-library/releases/download/v1.0.0/tryOnNode.umd.js) |
| **人物模型** · v1.0.0 | 25 张人物参考图，可接入试穿或生图节点。 | [下载](https://github.com/KIspar/toonflow-node-library/releases/download/v1.0.0/personModelNode.umd.js) |
| **电商技能** · v1.2.0 | 选择案例，在画布展开成组的提示词和生图节点。 | [下载](https://github.com/KIspar/toonflow-node-library/releases/download/v1.0.0/ecommerceSkillNode.umd.js) |
| **H3 视频反推** · v1.2.0 | 逐镜提取首帧和提示词，展开换装工作流。 | [下载](https://github.com/KIspar/toonflow-node-library/releases/download/v1.0.0/h3VideoReverseNode.umd.js) |
| **合并视频** · v1.0.1 | 拖动调整片段顺序，本地合并成 MP4。 | [下载](https://github.com/KIspar/toonflow-node-library/releases/download/v1.0.0/h3ShotMergeNode.umd.js) |
| **深度动作捕捉** · v1.1.1 | 本地提取 480p 或 720p 黑白深度视频。 | [插件](https://github.com/KIspar/toonflow-node-library/releases/download/v1.0.0/depthMotionNode.umd.js) · [运行文件](https://github.com/KIspar/toonflow-node-library/releases/download/v1.0.0/depth-motion-runtime.zip) |

## 安装

1. 从上面的列表下载插件。若下载了全部插件 ZIP，先解压。
2. 打开左侧「插件市场」，切到「已安装」，点击右上角橙色的「安装插件」。在文件选择器里选中对应的 `.umd.js`，例如 `tryOnNode.umd.js`。回到列表确认插件已启用。

![标记 1 为插件市场，2 为已安装，3 为安装插件](installEntry.png)

3. 打开项目画布，点击底部加号，在「添加节点」菜单中选择已安装的节点。

![标记 4 为画布底部加号，5 为三宫格生成](addNode.png)

安装深度动作捕捉时，把运行文件解压得到的整个 `depth-motion-v1` 文件夹放到 Toonflow 数据目录的 `assets` 中。使用 H3 换装工作流时，同时安装「合并视频」。

设计版单页可保存为 HTML 后用浏览器打开。首次下载需要登录 GitHub，访问权限由仓库管理。
