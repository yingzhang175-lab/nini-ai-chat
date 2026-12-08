# 妮妮的好朋友

一个运行在 Mac 上的多模型群聊应用。可以单独找一位 AI 聊天，也可以把几位 AI 拉进同一个群，为每位成员选择模型和角色。

## 下载 2.5.17

- [下载 macOS 应用](https://github.com/yingzhang175-lab/nini-ai-chat/releases/download/v2.5.17/Nini-AI-Chat-macOS-2.5.17.zip)
- [下载完整项目源码、构建说明和图片署名](https://github.com/yingzhang175-lab/nini-ai-chat/releases/download/v2.5.17/Nini-AI-Chat-Source-2.5.17.zip)
- [查看版本详情和文件校验值](https://github.com/yingzhang175-lab/nini-ai-chat/releases/tag/v2.5.17)

解压应用后，打开「大模型群聊.app」，窗口标题为「妮妮的好朋友」。支持 Apple 芯片和 Intel Mac，系统要求 macOS 13 或更高版本。模型请求需要 Node.js 22 或更高版本，应用也会尝试使用已安装的 ChatGPT 或 Codex 桌面端附带的 Node.js。此版本未经 Apple 公证。

## 群聊与隐私

- 在「模型连接」中为成员选择服务商，填入自己的 API Key。桌面版将密钥保存在使用者自己的 Mac 钥匙串。
- 在群里直接发消息，各成员会分别回答。输入 `@` 选择成员，可以只让点名的成员回复。一次失败只需重试该成员。
- 每个群和私聊的记录各自保存。单群可以单独备份和恢复。备份不导出钥匙串，但可能包含聊天里主动分享的个人信息。
- 发布的安装包和源码包不含作者的模型密钥、个人连接配置或聊天记录。

白猫主题插画经提供者同意随应用发布。成员头像的作者和使用条件见完整源码包中的 `assets/avatars/CREDITS.txt`。
