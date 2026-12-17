# dsh-phone-playbook

DSH Go（Android）手机操控的实战技能。记录读屏、点按、滚动、WebView 输入框长按粘贴、键盘遮挡与焦点恢复、确认卡，以及学习通章节测验和讨论的操作要点。

## 文件

- `SKILL.md`：技能正文，遵循 DSH 技能格式（YAML frontmatter + 指令）。
- `LICENSE`：MIT。

## 安装

```bash
git clone https://github.com/Sad-Bee666/dsh-phone-playbook.git \
  ~/.dsh/skills/dsh-phone-playbook
```

目录名保持 `dsh-phone-playbook`，DSH 才能按同名技能发现它。

## 读屏自启

DSH 没有单独的“技能自动加载”开关；用用户全局指令可以达到等效效果。把下面内容追加到 `~/.agents/AGENTS.md`：

```md
# 手机操控：读屏前自启技能

- 每次准备调用 `mcp__phone__screen` 或任何 `mcp__phone__*` 前，先加载 `dsh-phone-playbook` 技能，再按它的流程操作。
- 即使用户这一轮没有再次提到该技能，也要在读屏前先加载；用户明确要求跳过时除外。
- 该技能找不到时，继续遵循 `~/.dsh/AGENTS.md` 里的手机操控规则，不要因此停下整项任务。
```

保存后，新的一轮会读取这条规则。

## 适用范围

- 仅针对 Android 上的 DSH Go 手机操控（`mcp__phone__*`）。
- 覆盖学习通 `com.chaoxing.mobile` 的章节测验、复核页和手机端讨论。
- 不适用于 iOS、Android Shell，也不涉及修改 App 设置。
- 这是一个操作方法技能，不包含具体作业答案、账号或个人信息。

## 许可

[MIT](LICENSE)
