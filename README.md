# Cats

A tiny task list for the Mac, looked after by two cats, Winnie and Dobby. They live at the bottom of your screen;
rest the pointer on one and your list slides out.

**[Download the latest version](https://github.com/cyc115/focus-list/releases/latest)** (Macs with Apple silicon, macOS 14 or later)

## Install

1. Unzip the download and move **Cats** to Applications.
2. Open it. macOS stops it the first time, because Apple hasn't checked this app. Click **Done**.
3. Open **System Settings → Privacy & Security**, scroll down, click **Open Anyway** next to Cats, and confirm.

Until version 1.2.0 the app was called Focus List. If you have that one, delete it once Cats runs; your tasks and settings stay.

You do this once. After that the app updates itself: it looks for a new version once a day, installs it while you aren't using
it, and starts again. To decide yourself, switch off **Update by itself** in **Settings…**; new versions then wait there for a click.
Versions up to 1.6.0 always wait for that click.

## Your list is a text file

Your tasks are lines in a Markdown file on your Mac. Right-click a cat → **Settings…** to choose a file you have, for
example in an Obsidian vault, or to make a new one. Changes go both ways.

```markdown
- [ ] Water the plants
- [ ] Write the report 1h 📅 2027-01-15
    - [ ] find the numbers
- [ ] Dune #focus/reading
```

- A time at the end is an estimate: start the task's clock and a cat counts it down in yarn.
- `#focus/reading` puts a task on a second list called "Reading".
- Has the file other checkboxes too? Switch on **Only tasks tagged #focus**.
- Tasks you finish or delete stay in the file, ticked or crossed out.
- Time spent and notes are kept by the app, not in the file.

Your list stays on your Mac: no account, no server, no tracking. The app only asks GitHub once a day whether there is a new
version, and uses AI only if you switch it on.

## AI help, if you want it

With a key from [OpenRouter](https://openrouter.ai/settings/keys) in **Settings…**, Cats can break a task into steps, guess which
project it belongs to, and rate how much it matters in the long run. You pay OpenRouter for what you use, so give the key a
spending limit. The words of your tasks, and the goals you type in Settings, are then sent to OpenRouter. Without a key nothing is
sent and none of this shows. The key is kept in your Mac's Keychain.

If you use the Claude app, a cat shows a small sign when a Claude Code chat waits for your answer. It reads that from the
Claude app's files on your Mac; switch it off with **Tell me when Claude waits** in Settings.

## Good to know

- ⌃⌥T adds a task from anywhere.
- Drag a cat to move it. Right-click for more. Size, style (3D or pixel) and how much they do are in Settings.
- To remove the app, quit it, delete it from Applications, and delete `~/Library/Application Support/FocusList`
  (your tasks are in there, in `Tasks.md`, unless you chose another file).

---

## 中文说明

Mac 上的小任务列表，由两只猫 Winnie 和 Dobby 看着。把鼠标停在猫身上，列表就会滑出来。

1. 下载后解压，把 **Cats** 拖到"应用程序"。
2. 打开一次。因为没有经过苹果认证，macOS 会拦住，点"完成"。
3. 到 **系统设置 → 隐私与安全性**，往下拉，在 Cats 旁边点 **仍要打开**。

任务存在你自己电脑上的一个文本文件里。在猫身上点右键 → **Settings…**，可以换成你自己的文件（比如 Obsidian 里的笔记），也可以新建一个。
数据只在你的 Mac 上，不需要账号。

想用 AI 的话，在 **Settings…** 里填一个 [OpenRouter](https://openrouter.ai/settings/keys) 的 key：可以把任务拆成步骤、猜它属于哪个项目、评估长期影响。
费用由你付给 OpenRouter，建议给 key 设一个上限。任务的文字和你填的目标会发给 OpenRouter；不填 key 就什么都不发。

1.2.0 之前这个应用叫 Focus List。如果装过旧版，打开 Cats 之后把旧的删掉就行，任务和设置都会保留。

以后不用重新下载：应用每天到 GitHub 看一次有没有新版本，有的话会自己装好再重新打开。
想自己决定的话，在 **Settings…** 里关掉 **Update by itself**，新版本就会等你点一下再装。1.6.0 和更早的版本都需要点一下。
