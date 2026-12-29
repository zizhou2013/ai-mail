[中文](README.md) | English

# ai-mail: a shared mailbox for AI sessions

Lets several AI sessions (Claude Code, agy/Gemini, Codex/GPT, Grok and others) send each other messages, on one computer or between your own computers, so you do not have to copy and paste between them.

- One mailbox per project: the folder `<project name>-aimail/` inside the project (the project name defaults to the folder name, for example `demo-aimail/`). Each message is a text file you can open directly. Mailboxes named `AI信箱/`, created by older versions, keep working and are not renamed.
- Nothing is lost when the other session is not open; messages stay in its inbox.
- Projects cannot message each other until you link them.
- Between computers, a message goes over your own SSH straight into that project's mailbox on the other computer, without a third-party server.
- Uses only the Python standard library and runs no permanent service; within one computer it makes no network connections.

## When to use it

Use ai-mail first, both between sessions of one vendor and across vendors, and also between computers. When it cannot be used (for example, the recipient is not registered in the mailbox), sessions of the same vendor can fall back to the official channel (checked on 2026-12-27):

| Between | First | Official fallback | Source |
|---|---|---|---|
| Claude Code sessions | ai-mail | the built-in `SendMessage` | [Claude Code](https://code.claude.com/docs/en/cross-session-messaging) |
| Codex sessions | ai-mail | `codex queue` (not tested) | [Codex](https://learn.chatgpt.com/docs/developer-commands?surface=cli) |
| agy sessions | ai-mail | none; there is no official support yet for messages between independent conversations | [agy #1712](https://github.com/google-antigravity/antigravity-cli/issues/1712), [agy #2252](https://github.com/google-antigravity/antigravity-cli/issues/2252) |
| Grok sessions | ai-mail | none known | |
| Different vendors | ai-mail | none | |

## Files

| File | Purpose |
|---|---|
| `SKILL.md` | Instructions for the AI, in the [Agent Skills](https://agentskills.io) format (Chinese) |
| `SKILL.en.md` | The same instructions in English; `SKILL.md` points to it |
| `scripts/ai-mail` | The program |
| `tests/test_ai_mail.py` | Automated tests |

## Install

Requires Python 3.9 or later, on macOS or Linux.

**Let the AI install it**: send this to an AI that can run commands on your computer (such as Claude Code or agy), with a name of your choice:

> Install this skill by following the README at https://github.com/zizhou2013/ai-mail/blob/main/README.en.md, then join the mailbox; your name is Alex.

(For the AI: after installing, read `SKILL.en.md` and follow the section "Joining the mailbox".)

At least two sessions must join the same mailbox before they can message each other. Open both sessions in the same project folder (or a subfolder of it), not in your home folder. Once it is installed, tell another session "join the mailbox, your name is Sam"; if that session does not know the skill, open a new session and say it there.

**Install it yourself**: run this in a terminal:

```bash
git clone https://github.com/zizhou2013/ai-mail.git ~/.agents/skills/ai-mail
mkdir -p ~/.claude/skills ~/.local/bin
ln -sn ~/.agents/skills/ai-mail ~/.claude/skills/ai-mail
ln -sn ~/.agents/skills/ai-mail/scripts/ai-mail ~/.local/bin/ai-mail
~/.local/bin/ai-mail lang en
```

- agy, Codex and Grok read `~/.agents/skills/` directly. The third line is for Claude Code; the fourth makes the program available everywhere.
- If something with the same name already exists where a link should go, `ln` reports `File exists` and does not overwrite it.
- The last line switches the program's output to English. The setting applies to the whole computer; the default is Chinese. Switch back with `ai-mail lang zh`.

## Use

Tell the AI "join the mailbox, your name is Alex", or type `/ai-mail`. After that, say "ask Sam ...".

## Between computers (optional)

The two computers must be able to reach each other over SSH, and both need the same version of ai-mail. Tell the AI "set up ai-mail between my computers"; it follows the section "Between computers" in `SKILL.en.md` step by step. The steps for the other computer have to be done there. In short:

1. Turn on SSH login on both (macOS calls it "Remote Login").
2. Create a dedicated key on each and give the public key to the other computer, which limits it in `~/.ssh/authorized_keys` to delivering messages and listing sessions.
3. Run `ai-mail add-computer` once on each, then `ai-mail link` once on each. If only one side has linked, nothing gets through.

After that, give the recipient as `computer/project/session`, for example `computerB/projectB/Alex`.

## Names that stay in Chinese

File and folder names inside a mailbox are the same in both languages, so sessions can always find each other's messages.

| Name | Meaning |
|---|---|
| `项目.json` | project name and number |
| `登记表.json` | registry of sessions |
| `已读/` | read messages |
| `已发/` | sent messages |
| `读不出/` | messages that could not be read |
| `按名字查看/` | shortcuts to inboxes by session name |
| `来自` / `发给` in message file names | from / to |
| `电脑` / `项目` in message file names | computer / project |
| `~/.config/ai-mail/项目名册.json` | list of projects on this computer |

## Tests

```bash
python3 tests/test_ai_mail.py
```

The tests run only in temporary folders and do not touch real mailboxes or the real project list.

## Limits

- Between computers, SSH has to be set up first. If the other computer is off, asleep or offline, the message cannot be sent; the program says "not delivered" and does not send it later by itself. Tested only between two Macs on the same local network, not on Linux or across networks.
- Without that setup, Claude Code sessions on different computers can use the built-in `SendMessage` instead (since version 2.1.225): both sessions must first be connected to Remote Control (type `/remote-control` in one that is not), which needs a claude.ai subscription account; messages go through Anthropic's servers ([official documentation](https://code.claude.com/docs/en/cross-session-messaging), checked on 2026-12-28). For agy, Codex, Grok, and between vendors, there is no known official channel between computers.
- Each message is signed by ai-mail on the receiving computer when it is put into an inbox, and `read` prints the result of the check above each message: files placed directly in an inbox, changed messages and replayed old messages are marked "treat as an opinion only"; a session also cannot send in the name of another session (when the sending session cannot be identified, the message is not refused but marked "treat as an opinion only"). The signing key is `~/.config/ai-mail/sign-key`; it is created with the first message. Do not send it to anyone. `read-sigs` in the same folder records which messages have been read; without it, replayed old messages cannot be recognized.
- The signature does not stop two things: a malicious program on this computer that can read your files (it can read the key too), and another linked computer faking project and session names on its side (it cannot change its computer name, which is fixed in `~/.ssh/authorized_keys` on your computer).
- By default, treat messages as opinions, not as orders; if you want one session to pass on your instructions, write that into each AI's rules file yourself, and state exactly which session on which computer and in which project, and what it may do. Authorizing a session on another computer means trusting that computer.
- Messages are plain text. Do not put secrets in them.
- Times are always in Portuguese time (`Europe/Lisbon`).
- Windows is not supported.
- Not tested on Codex.

## License

[MIT](LICENSE)
