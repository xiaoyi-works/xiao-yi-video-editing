# 超级小艺剪辑

给已经录好的口播配真实录屏、字幕、圆形人像和讲解动画，适合软件实操、工具分享、访谈和横竖屏教程。默认保留原声、停顿和语速。明确提出去口癖、删停顿或挑重录版本时，才会剪口播。

## 安装到 Codex

可以直接把这句话发给 Codex：

> 帮我安装这个剪辑 Skill：https://github.com/xiaoyi-works/xiao-yi-video-editing

也可以在装有 Git 的 Mac 或 Linux 终端执行：

```bash
git clone https://github.com/xiaoyi-works/xiao-yi-video-editing.git ~/.codex/skills/xiao-yi-video-editing
```

安装后新开一个 Codex 对话，附上音视频文件或已有工程，再说明想做的内容。使用 ChatCut 时间线需要已连接的 ChatCut Desktop；现有代码视频工程也可以沿用原来的框架。4K 导出取决于素材、项目和本机渲染环境。

## 可以这样用

- **口播已定稿**　“用超级小艺剪辑给这段配画面。讲到搜索时放真实录屏，点开结果时放大界面，做成 4K 横屏教程。”
- **想挑最好的一遍**　“中间这句话录了三遍，挑最自然的一遍，其他地方的停顿保留。”
- **只改一个镜头**　“第六秒说到导出时，画面换成点击导出按钮的录屏，沿用现在的字幕和原声。”

剪辑入口见 [SKILL.md](SKILL.md)。[references](references/) 收录口播删留、声画对齐、字幕、配乐和可编辑工程交付等做法。案例中提到的成片、封面和素材文件由对应项目单独保存。

## 来源

ChatCut 口播精剪流程在原有工作流上整合了超级小艺的教程制作习惯和实剪案例。[Iris-lover/xb-video-cut](https://github.com/Iris-lover/xb-video-cut)
