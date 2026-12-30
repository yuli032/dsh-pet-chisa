# dsh-pet-chisa · 千咲桌宠

> **基于 [PC2005-cloud/dsh-pet](https://github.com/PC2005-cloud/dsh-pet)（MIT 许可证）二次创作。**
> 本仓库是它的 fork：插件框架、动画引擎、物理系统、DSH 接入全部来自上游，在此向原作者致谢。
> 本 fork 的改动：角色替换为《鸣潮》朽叶千咲的 Q 版形象、24 段自制透明动画、千咲人设与台词、默认配置与菜单定制。

![千咲 Q 版形象](assets/screenshots/chisa-character.jpg)

## ⚠️ 非官方粉丝二创声明

- 本项目是**非官方粉丝二次创作**，与库洛游戏（KURO GAMES）无任何关联，未获官方授权或背书。
- 「千咲 / 朽叶千咲」及《鸣潮》相关角色形象的知识产权归库洛游戏所有。
- 本仓库全部角色素材（立绘、动画、头像）均为 **AI 生成的粉丝二创**，仅供个人学习与交流，**不得用于商业用途**。
- 素材不适用本仓库软件部分的 MIT 许可证（见 LICENSE 末尾说明）。若权利方提出异议，将立即下架相关素材。

## 这是什么

一只赖在 DeepSeek Harness（DSH）里的千咲 Q 版桌宠：星炬学院工学部优等生，黑长直红瞳，鬓系红绳，随身大剪刀。冷静克制、偶尔傲娇，喜欢巧克力棒（自称为了补能效率）、本格推理小说和手冲咖啡。

**24 段自制透明动画**（VP9-alpha webm，640×360）：

| 类别 | 内容 |
| --- | --- |
| 日常 | 待机呼吸、东张西望、原地踏步走路、侧身轻快小跑 |
| 交互 | 点击回应 ×5（颔首/后仰/傲娇/挥手/害羞）、拖拽悬空、碰撞眩晕扶额 |
| 小动作 | 吃巧克力棒、解弦剪线、咖啡机做咖啡、看本格推理小说 |
| 睡觉 | 三段接力（入睡→循环→醒来），千咲化梦话与台词 |
| 碎碎念 | 发呆碎碎念、对屏碎碎念（千咲人设驱动，DSH 内接模型） |
| 工作状态 | 思考解析 / 忙碌剪线 / 清点归档 / 等待确认，跟随 DSH 会话联动 |

继承上游全部能力：透明置顶桌面窗、鼠标穿透、拖拽抛掷物理、右键菜单、待办、笔记、对话、多开、pet pack、独立模式。功能详解见 [FEATURES.md](FEATURES.md)，配置说明见 [CONFIG.md](CONFIG.md)。

## 安装

前置要求（Node.js ≥ 22.12、DSH 启动器）见 [INSTALL.md](INSTALL.md)。

```sh
# 从本仓库源码安装（clone → 构建 → 装进 profile）
git clone https://github.com/chisa-pet/dsh-pet-chisa.git
cd dsh-pet-chisa
npm install
npm run build
# --profile 按你在用的界面填：dsh web → web；桌面应用 → desktop
dsh plugin --profile web add file:./
```

装完**重开 DSH**。千咲默认出现在浏览器 overlay 与桌面透明窗（`display: "both"`，设置页可改）。大小、位置、物理参数、显示位置等在 **DSH 设置 → 桌宠配置** 调节；高级配置（动画池/权重/台词）手改 `$DSH_HOME/dsh-pet-chisa/main-config.jsonc`，格式与包内 [assets/config.jsonc](assets/config.jsonc) 一致。

> 注：本 fork 的包名、入口 ID、路由前缀与数据目录均为 `dsh-pet-chisa`，**可与上游 dsh-pet 同时安装共存**，互不冲突。

### 独立模式（无需 DSH）

```sh
npm install && npm run build
npm run standalone     # http://127.0.0.1:3080/dsh-pet-chisa-7340/
```

独立模式可用动画链/点击/拖拽/右键菜单；余额、碎碎念、对话等依赖 DSH 模型连接的功能不可用（上游能力边界，见 [INSTALL.md](INSTALL.md)）。

## 持续更新

本项目**会持续更新**：后续计划扩充更多小动作与玩耍分类、成功/出错档专属工作动画、千咲表情包（对话配图）、余额档位动画等。每次内容更新走「push + 版本号递增」发布，欢迎 Watch / Star 获取动态，更新日志见 Releases。

## 与上游的差异

| 项 | 上游 dsh-pet | 本 fork |
| --- | --- | --- |
| 角色 | 蓝发小女仆（大肥鱼） | 千咲 Q 版（AI 生成二创） |
| 动画 | 115 段 | 24 段千咲自制（持续扩充） |
| 包名 / 入口 ID | `dsh-pet` | `dsh-pet-chisa`（可与上游共存） |
| 路由前缀 | `/dsh-pet-7340` | `/dsh-pet-chisa-7340` |
| 数据目录 | `~/.dsh/dsh-pet` | `~/.dsh/dsh-pet-chisa` |
| 人设 / 台词 | 小女仆 | 千咲（冷静理性 + 微量傲娇 + 结构解析梗） |
| 表情包 / 吃白饭玩法 | 内置 | 暂未提供（后续更新） |

素材制作管线（AI 绿幕视频 → ffmpeg 抠像 → VP9-alpha webm）见 [MAKE-YOUR-OWN-PET.md](MAKE-YOUR-OWN-PET.md) 与 `pipeline-upstream/`。

## 许可证与致谢

- 软件部分：MIT（保留上游版权声明，见 [LICENSE](LICENSE)）
- 角色素材：AI 生成粉丝二创，角色知识产权归库洛游戏，仅限个人学习交流、禁止商用
- 感谢 [PC2005-cloud](https://github.com/PC2005-cloud) 创造的 dsh-pet 框架与完整文档