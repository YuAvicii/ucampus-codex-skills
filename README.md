# U校园 Codex 技能包

仅适用于《新探索研究生英语（基础级）视听说教程》Unit 1–6（ISBN 978-7-5213-2799-1）。

<img src="assets/textbook-cover.png" alt="《新探索研究生英语（基础级）视听说教程》教材封面" width="260">

- [课程作答与进度核对](ucampus-coursework/SKILL.md) 包含答案页索引、作答流程和提交验收。
- [口语录音](ucampus-speaking/SKILL.md) 包含口语台词、示例 WAV 和 Windows 音频生成及播放脚本。

## 安装

1. 从 [GitHub Releases](https://github.com/YuAvicii/ucampus-codex-skills/releases) 下载 `ucampus-codex-skills.zip`，然后解压。
2. 把 `ucampus-coursework` 和 `ucampus-speaking` 两个目录并排复制到 `~/.agents/skills/`。Windows 对应 `%USERPROFILE%\.agents\skills\`，目录不存在时可以新建。确认两个目录下各有自己的 `SKILL.md`。
3. 在 Codex 桌面端的「技能」列表中确认两项技能都已加载。若未显示，重启 Codex 后再检查。[Codex 官方技能说明](https://learn.chatgpt.com/docs/build-skills#where-codex-loads-local-skills)

## 使用教程

在 Codex 桌面端开启一个本地对话，复制下面任意一条指令到输入框发送。也可以键入 `$` 选择技能，再输入你要处理的单元、任务和提交要求。

### 只查学习进度

```text
用 $ucampus-coursework 打开 U校园，查看本教材 Unit 1–6 的学习进度。只核对进度，列出各单元尚未完成的必修任务。
```

### 补齐全课程的单元题和口语

Codex 会逐个检查 Unit 1–6，找出未完成的单元，补齐其中未完成的单元题和口语题。作答前会问你希望最终达到多少分，并确认目标是课程总分还是每个单元的最低分。已给出分数和计分范围时可直接开始。

```text
用 $ucampus-coursework 检查本教材 Unit 1–6，找出未完成的单元，把这些单元尚未完成的习题和口语题全部做答。开始作答前先问我希望最终达到多少分，最后核对完成进度和成绩。
```

### 补做并核验指定单元

```text
用 $ucampus-coursework 完成本教材 Unit 2 中尚未完成的必修客观题。提交后核对完成状态和成绩，并列出待处理的项目。
```

### 练习口语

```text
用 $ucampus-speaking 打开本教材 Unit 4 的口语题，先核对题目并生成示范音频。我会自己朗读，录完后请帮我检查回放和评分。
```

## 网页登录与录音

在线任务会通过 Codex 可控制的浏览器打开 [U校园网页版](https://uai.unipus.cn/)。按提示在网页上登录，看到「我的课程」后，回到 Codex 回复「已登录，请继续」。已经打开对应课程或习题时，技能会沿用当前页面。

Windows 语音生成需要 PowerShell 7 和英文系统语音。网页录音需要在浏览器中授予 U校园麦克风权限。按[录音流程](ucampus-speaking/references/recording-workflow.md)先测试一条并听回放。

教材与参考答案来源见[答案索引](ucampus-coursework/references/answer-index.md)。

## 致谢

感谢大家的关注和支持！如果这套技能对你有帮助，欢迎给仓库点个 ⭐ Star。
