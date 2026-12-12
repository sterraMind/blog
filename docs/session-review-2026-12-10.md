# 会话回顾：我们都做过啥

> 数据来源：OpenViking 索引的 7200 条会话记录（opencode 5215 + dsh 1280 + dev4090 535），按项目分组后逐组抽样，共 84 个项目分组、204 个样本。
> 生成时间：2026-12-10

## 一、总体规模

| 来源 | 会话数 | 说明 |
|------|--------|------|
| opencode | 5215 | 主力开发环境，覆盖所有项目 |
| dsh | 1280 | DeepSeek Harness 会话，含 QQ 机器人、子代理任务 |
| dev4090 | 535 | 远程开发机上的会话 |
| **合计** | **7200** | 按项目路径分组为 84 组 |

## 二、主要项目（按会话量排序）

### 1. image-manage（约 3064 条会话）
最大的项目。opencode 侧 2769 条 + dsh 侧 295 条。
- **builder 子项目**：图像管理器的核心构建工作
- **QianliCloud 集成**：千里云文件搜索、CLI user 子命令、搜索功能对接
- **Miniconda 部署**：Python 环境部署与配置
- **子代理协作**：explore、Sisyphus-Junior、librarian、fixer 等子代理承担搜索、审计、修复任务
- **本地文件审计**：只读审查工作目录、面试准备专员任务
- **图像分析**：look_at 图像描述、anime 风格判断

### 2. opencode 配置与排查（约 1238 条）
AppData/Roaming/opencode 下的会话，主要是 opencode 本身的配置问题排查：
- omo 自动 agent 提示词注入配置排查
- NIM 请求兼容性修复
- 内存泄漏根因定位
- 插件与 MCP 服务器配置

### 3. dev4090 远程开发（约 541 条）
通过 SSH 连接 dev4090 开发机的工作：
- oh-my-opencode-slim GLM 配置调研
- UU 远程加入开机启动项
- ComfyUI 节点验证与基础镜像更新
- qianli-cloud CLI、ntfy 通知投递
- sub2api-team 容器排查、薪资谈判建议
- tmux 中 nu+opencode 退出问题

### 4. employer 项目（约 270 条）
雇主/招聘相关项目：
- 数据预处理与匹配表格搜索
- 模型训练、Jupyter 环境
- 数学建模范文结构检查

### 5. OpenCode 服务分析（254 条）
- 内存泄漏根因定位（oracle 子代理）
- WSL sparse 问题、图标问题

### 6. DeepSeek Harness 配置（198 条）
Documents/deepseek-harness 下的会话：
- chatModel 改为 group/local 配置
- whisperModel 文字生成
- ComfyUI 基础镜像更新状态跟踪

### 7. 本地系统任务（160 条）
localhost 项目下的系统级任务：
- Firefox 内容进程内存占用调研
- C 盘占用量化（排除 Videos 和 Steam）
- 审批策略变更（ask → never ask）

### 8. whitetuner 迁移（112 条）
- 迁移产物清理计划（Sisyphus-Junior）
- 监控脚本复用、图像分析

### 9. DSH 会话状态标记插件（107 条）
- 插件新功能设计调研（只读，不改源码）
- bili-recovery 会话状态标记

## 三、专项研究与调研

### 游戏与娱乐
- **ksl-tarkov（克苏鲁三角洲）**：60 条会话，Godot 4.7.2 游戏开发，录像 QA 方法论、战斗系统、资产方案
- **tboisaac-android**：71 条，Android 上跑 Windows 版《以撒的结合》，GameNative Wine 启动配置调研
- **kancolle-agent**：96 条，舰队 collection agent 插件开发
- **backpack**：背包乱斗制作
- **game_ge**：3D 原神类游戏开发计划
- **misc_opencode-ma**：3D 超级马里奥贪吃蛇

### AI 与模型
- **supertuner**：63 条，竞品与可行性调研（RTX 3070 Ti 8GB 显存约束）
- **mesh**：59 条，ninfer-all 在 RTX 3090 部署调研、adb 控制 a59s 电池健康
- **anygpu**：42 条，理论论文调研
- **magpie**：32 条，magpie 网关 claude_dirs.go 源码分析、poolside/laguna 缓存排查、kimi work 安装
- **omniagent**：18 条，Codex 架构与 agent 模式调研
- **agentos**：38 条，Agent OS 运行时治理框架市场调研
- ** kohya_ss**：14 条，图像生成模型训练（multimodal-looker）

### 音乐与内容
- **AgentStudio**：57 条，音乐制作调研（Ophidian 风格、REAPER 避坑清单）
- **音乐制作**：音乐图片批量合成视频

### 工具与基础设施
- **dsh-simple-remote**：7 条，前端安全审计、DSH 内部架构调研
- **reflective-skill**：18 条，OpenCode skill 规则、Claude Code skills 安装
- **cusgett**：32 条，地图分析产物、配置与工具查找
- **frp-module**：FRP 自动下载与启动自启模块
- **s3**：Tailscale DERP 连接问题
- **redirector**：用 Lehmaning 身份提交 Redirector.json

### QQ 机器人
- **dsh-qqbot 系列**（whale 16 + gpt 9 + 主 6 = 31 条）：QQ 机器人对话，身份问答、PTC 模式、bot 命令
- **scoop-pers**：9 条，QQ 机器人 + 数学阅读助手（Riemann）

## 四、杂项与测试

- **opencode|other**（92 条）：测试消息、精确回复请求
- **home**（90 条）：gemini-cli settings.json 错误调试、新会话
- **Applications_work**（106 条）：工作应用相关
- **opencode-benchmark-dashboard**（26 条）：FizzBuzz 实现、基准测试
- **Videos**（22 条）：录像采集流程核对
- **Documents**（5 条）：文件夹组织系统调研
- **Downloads**（9 条）：模型讨论、文件夹清单整理
- 其他零散：nvim 配置检查、scanner、puter 教程链接、xdg-ninja MSYS2 检查、scoop 运行异常排查、zanhua-server 测试、minio-m 提交、wan22 基准测试

## 五、工作模式特征

从会话内容可以看出几个稳定的工作模式：

1. **子代理分工明确**：explore（本地探索）、librarian（网络调研）、oracle（方案评审）、fixer（修复）、Sisyphus-Junior（批量任务）、multimodal-looker（图像分析）等子代理承担专项任务，主代理负责协调。

2. **调研先行**：大量会话以「只读调研」「网络调研」「可行性分析」开头，先查资料再动手。

3. **dev4090 远程协作**：通过 SSH 连接 dev4090 处理 GPU 相关任务（模型部署、ComfyUI、图像生成）。

4. **QQ 机器人集成**：dsh-qqbot 系列会话显示 QQ 机器人已接入，支持身份问答和命令交互。

5. **项目跨度广**：从图像管理器、游戏开发、AI 模型调研到音乐制作，覆盖开发、研究、创作多个领域。