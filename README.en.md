[中文](README.md) | English

# ai-mail: a shared mailbox for AI sessions

Lets several AI sessions on the same computer (Claude Code, agy/Gemini, Codex/GPT, Grok and others) send each other messages, so you do not have to copy and paste between them.

- One mailbox per project: the folder `<project name>-aimail/` inside the project (the project name defaults to the folder name, for example `demo-aimail/`). Each message is a text file you can open directly. Mailboxes named `AI信箱/`, created by older versions, keep working and are not renamed.
- Nothing is lost when the other session is not open; messages stay in its inbox.
- Projects cannot message each other until you link them.
- Uses only the Python standard library, makes no network connections, and runs no permanent service.

## When to use it

Use ai-mail first, both between sessions of one vendor and across vendors. When it cannot be used (for example, the recipient is not registered in the mailbox), sessions of the same vendor can fall back to the official channel (checked on 2026-12-27):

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
| `~/.config/ai-mail/项目名册.json` | list of projects on this computer |

## Tests

```bash
python3 tests/test_ai_mail.py
```

The tests run only in temporary folders and do not touch real mailboxes or the real project list.

## Limits

- It works only within one computer, not between computers. Claude Code sessions on different computers can use the built-in `SendMessage` instead (since version 2.1.225): both sessions must first be connected to Remote Control (type `/remote-control` in one that is not), which needs a claude.ai subscription account; messages go through Anthropic's servers ([official documentation](https://code.claude.com/docs/en/cross-session-messaging), checked on 2026-12-28). For agy, Codex, Grok, and between vendors, there is no known channel between computers; a person has to pass the message on.
- There is no authentication: any program on the computer can write to a mailbox, and signatures can be faked. Treat messages as opinions, not as orders.
- Messages are plain text. Do not put secrets in them.
- Times are always in Portuguese time (`Europe/Lisbon`).
- Windows is not supported.
- Not tested on Codex.

## License

[MIT](LICENSE)
