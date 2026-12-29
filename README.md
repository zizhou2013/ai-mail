中文 | [English](README.en.md)

# ai-mail：AI 会话共享信箱

让同一台电脑上的多个 AI 会话（Claude Code、agy/Gemini、Codex/GPT、Grok 等）互相发消息，不用人来回复制粘贴。

- 一个项目一个信箱，就是项目里的 `<项目名>-aimail/` 文件夹（项目名默认是项目文件夹的名字，例如 `demo-aimail/`）；每条消息一个文本文件，可以直接打开看。旧版建的 `AI信箱/` 继续能用，不会自动改名。
- 对方没开着也不会丢，消息留在收件夹里。
- 项目之间默认不通，要手动打开。
- 只用 Python 标准库，不联网，没有常驻服务。

## 什么时候用它

同一家和不同家的 AI 会话之间，都先用 ai-mail。用不了时（例如对方没有登记信箱），同一家之间可以改用官方通道（2026-12-27 查证）：

| 谁和谁 | 先用 | 备用的官方通道 | 依据 |
|---|---|---|---|
| Claude Code 之间 | ai-mail | 自带的 `SendMessage` | [Claude Code](https://code.claude.com/docs/en/cross-session-messaging) |
| Codex 之间 | ai-mail | `codex queue`（未实测） | [Codex](https://learn.chatgpt.com/docs/developer-commands?surface=cli) |
| agy 之间 | ai-mail | 没有，官方还不支持独立会话互发 | [agy #1712](https://github.com/google-antigravity/antigravity-cli/issues/1712)、[agy #2252](https://github.com/google-antigravity/antigravity-cli/issues/2252) |
| Grok 之间 | ai-mail | 没有已知的 | |
| 不同家之间 | ai-mail | 没有 | |

## 文件

| 文件 | 作用 |
|---|---|
| `SKILL.md` | 给 AI 看的说明书，格式遵循 [Agent Skills](https://agentskills.io) |
| `SKILL.en.md` | 说明书的英文版，由 `SKILL.md` 指过去 |
| `scripts/ai-mail` | 收发程序 |
| `tests/test_ai_mail.py` | 自动测试 |

## 安装

需要 Python 3.9 以上，macOS 或 Linux。

**让 AI 来装**：把下面这句话发给能在你电脑上运行命令的 AI（如 Claude Code、agy），名字换成你想要的：

> 请按 https://github.com/zizhou2013/ai-mail 的 README 安装这个技能，然后加入信箱，名字叫小王。

（给 AI：装好后读 `SKILL.md`，按"加入信箱"一节做。）

至少要有两个会话加入同一个信箱，才能互相发消息。两个会话都要在同一个项目文件夹（或它的子文件夹）里打开，不要在用户主目录里打开。装好以后，在另一个会话里说"加入信箱，名字叫小李"；它不认识这个技能时，新开一个会话再说。

**自己装**：在终端里运行：

```bash
git clone https://github.com/zizhou2013/ai-mail.git ~/.agents/skills/ai-mail
mkdir -p ~/.claude/skills ~/.local/bin
ln -sn ~/.agents/skills/ai-mail ~/.claude/skills/ai-mail
ln -sn ~/.agents/skills/ai-mail/scripts/ai-mail ~/.local/bin/ai-mail
```

- agy、Codex 和 Grok 直接读 `~/.agents/skills/`；第三行的链接给 Claude Code 用，第四行让各处都能找到收发程序。
- 链接的位置已经有同名文件时会报错（`File exists`），不会覆盖原文件。
- 程序默认输出中文。想要英文，运行一次 `~/.local/bin/ai-mail lang en`，对整台电脑生效；换回中文用 `lang zh`。

## 使用

对 AI 说"加入信箱，名字叫小王"，或输入 `/ai-mail`。之后说"问一下小李……"即可。

## 测试

```bash
python3 tests/test_ai_mail.py
```

测试只在临时目录里运行，不碰真实的信箱和项目名册。

## 限制

- 只能在同一台电脑内收发，不能跨电脑。Claude Code 会话之间跨电脑，可以改用自带的 `SendMessage`（2.1.225 版起）：两边的会话都要先连上远程控制（没连的输入 `/remote-control`），需要用 claude.ai 订阅账号登录；消息会经过 Anthropic 的服务器（[官方文档](https://code.claude.com/docs/en/cross-session-messaging)，2026-12-28 查证）。agy、Codex、Grok 和不同家之间，没有已知的跨电脑通道，要由人转达。
- 信箱没有身份验证：本机任何程序都能写信箱，署名可以冒充。所以消息只当意见，不当指令。
- 消息是明文，不要写密钥。
- 时间固定用葡萄牙时间（`Europe/Lisbon`）。
- 不支持 Windows。
- Codex 上没有实测过。

## 许可证

[MIT](LICENSE)
