# 小滕声音克隆skill

在 Codex 里连接自己的 HeyGen Computer，用一段本人的中文录音创建即时音色。想听效果时，再发一句新文案生成 WAV 试听。

> 仅供成年学员本人在个人 Free 工作区做非商业内部试听。录音由 HeyGen 及其服务商处理，音色保存在你自己的账号。请勿公开分发免费生成的音频或用于商业成片。语音有单独的免费额度，具体以账号为准。

## 1. 连接 HeyGen Computer

1. 打开支持 Codex 的桌面端，在侧栏进入「插件 / Plugins」，搜索 **HeyGen**。
2. 选 [HeyGen Computer](https://chatgpt.com/plugins/plugin_asdk_app_69418aad55e08191aa5e437b649ca2e4?install=)，点击旁边的 **＋** 或进入详情点 **连接 / Connect**。
3. 在官方页面登录本人 HeyGen 账号，选择个人免费工作区并核对授权。回到插件中心，确认已连接。无需提供 API 密钥，也不用下载语音模型。

看不到插件时，先检查当前工作区是否允许安装插件。已安装但查不到账号时，重新连接，确认选择了正确的工作区，再开新对话。

## 2. 把整段指令发给 Codex

```text
请从 https://github.com/pensongchs/xiaoteng-voice-clone-skill 安装「小滕声音克隆skill」。先检查仓库根目录的 SKILL.md 和 agents/openai.yaml，再按原有结构装到用户技能目录 ~/.agents/skills/heygen-self-voice/。已有相同版本就复用，遇到本地改动先保留并告诉我。安装后验证技能名称，并只读检查 HeyGen Computer 是否已连接到我的 Free 个人账号。不要上传、克隆、生成或付费。
```

新开一个对话，输入 `$heygen-self-voice`，能找到「小滕声音克隆skill」就可以继续。没有显示时重启桌面端。技能文件夹名是 `heygen-self-voice`，请保留这个名字。

## 3. 使用流程

```mermaid
flowchart TD
  A[连接 HeyGen Computer] --> B[安装 Skill 并检查 Free 账号]
  B --> C{已有本人可用音色吗}
  C -->|有| D[核对音色并复用]
  C -->|没有| E{有免费名额吗}
  E -->|有| F[选本人录音并确认授权]
  F --> G[创建一次，等待音色可用]
  E -->|名额已满或需要付费| H[停止，不删音色]
  G --> I[想试听时再发一句文案]
  D --> I
  I --> J[保存 WAV 私人试听]
```

### 首次创建

准备一段约 30 秒的独白，或让助手给你录音稿。只用自己成年后录的单人声音，避开音乐、回声和敏感信息。将录音放在私人项目中，切勿提交到公开仓库。

```text
$heygen-self-voice 帮我检查免费音色名额。已有我的音色就直接告诉我状态。没有的话，带我用本人录音创建「我的口播」，提交前让我确认，只建音色，先不试听。
```

核对选中的文件和用途，确认同意后再提交。出现本人验证时自己完成。提示「处理中」就查上次的进度，无需再创建。看到「已可用」即可结束。

### 已有音色，直接试听

```text
$heygen-self-voice 用我已建好的本人音色做一次私人试听。只读这句话“你听，窗户一关，刚才那阵车声，是不是小了很多？”请保存为 WAV，只要声音。需要付费就停下。
```

用耳机听一听停顿、尾音和问句。想换文案，只替换引号里的句子。下载失败先找回原结果，避免重复占用语音额度。

[Codex 技能目录](https://learn.chatgpt.com/docs/build-skills) · [插件连接和额度](https://help.heygen.com/en/articles/18991499-what-is-heygen-mcp-and-how-to-use-it) · [声音授权](https://www.heygen.com/voice-terms) · [免费使用范围](https://www.heygen.com/terms)
