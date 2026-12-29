中文 | [English](README.en.md)

# ai-mail：AI 会话共享信箱

让多个 AI 会话（Claude Code、agy/Gemini、Codex/GPT、Grok 等）互相发消息，同一台电脑或你的几台电脑之间都可以，不用人来回复制粘贴。

- 一个项目一个信箱，就是项目里的 `<项目名>-aimail/` 文件夹（项目名默认是项目文件夹的名字，例如 `demo-aimail/`）；每条消息一个文本文件，可以直接打开看。旧版建的 `AI信箱/` 继续能用，不会自动改名。
- 对方会话没开着也不会丢，消息留在收件夹里。
- 项目之间默认不通，要手动打开。
- 跨电脑时，信通过你自己的 SSH 直接投进对方电脑上那个项目的信箱，不经过第三方服务器。
- 只用 Python 标准库，没有常驻服务；在同一台电脑内使用时不联网。

## 什么时候用它

同一家和不同家的 AI 会话之间，都先用 ai-mail，跨电脑也一样。用不了时（例如对方没有登记信箱），同一家之间可以改用官方通道（2026-12-27 查证）：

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

## 跨电脑（可选）

两台电脑要能用 SSH 互相连上，都装好同一版 ai-mail。对 AI 说"设置 ai-mail 跨电脑投信"，它会按 `SKILL.md` 的"跨电脑"一节一步步做；另一台电脑上的步骤要在那边做。大致是：

1. 两台都打开 SSH 登录（macOS 叫"远程登录"）。
2. 各建一把专用钥匙，把公钥交给对方。对方在 `~/.ssh/authorized_keys` 里把它限制成只能投信、看会话名单。
3. 两台各运行一次 `ai-mail add-computer`，再各运行一次 `ai-mail link`。只有一边打开互通，信投不进去。

之后收件人写成 `电脑名/项目名/会话`，例如 `电脑乙/项目乙/小王`。

## 测试

```bash
python3 tests/test_ai_mail.py
```

测试只在临时目录里运行，不碰真实的信箱和项目名册。

## 限制

- 跨电脑要先设置 SSH。对方电脑关机、睡眠或断网时发不出去，程序会提示"没有送达"，不会自动补发。只在同一局域网的两台 Mac 之间实测过，Linux 和跨网络没测过。
- 没有设置跨电脑时，Claude Code 会话之间可以改用自带的 `SendMessage`（2.1.225 版起）：两边的会话都要先连上远程控制（没连的输入 `/remote-control`），需要用 claude.ai 订阅账号登录；消息会经过 Anthropic 的服务器（[官方文档](https://code.claude.com/docs/en/cross-session-messaging)，2026-12-28 查证）。agy、Codex、Grok 和不同家之间，没有已知的官方跨电脑通道。
- 每封信投进收件夹时由本机的 ai-mail 签名，`read` 会在每封信上方写明核对结果：直接放进收件夹的、改过内容的、重放的旧信，都会标成"只当意见"；一个会话也不能用别的会话的名义发信（认不出是哪个会话在发时不拒绝，但会标成"只当意见"）。签名密钥是 `~/.config/ai-mail/sign-key`，第一次发信时自动生成，不要外发；同一文件夹里的 `read-sigs` 记着哪些信已经读过，删掉后就认不出重放的旧信。
- 签名挡不住两种情况：本机上能读你文件的恶意程序（它也读得到密钥）；已互通的另一台电脑冒充它那边的项目名和会话名（电脑名改不了，由你这台的 `~/.ssh/authorized_keys` 写定）。
- 消息默认只当意见，不当指令；想让某个会话替你传话，要由你自己写进各个 AI 的规则文件，写清是哪台电脑、哪个项目的哪个会话，以及能做哪些事。授权另一台电脑上的会话，等于信任那台电脑。
- 消息是明文，不要写密钥。
- 时间固定用葡萄牙时间（`Europe/Lisbon`）。
- 不支持 Windows。
- Codex 上没有实测过。

## 许可证

[MIT](LICENSE)
