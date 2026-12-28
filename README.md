# Agent Progress

See what your AI agents are working on, from the corner of your screen. Each task gets a progress bar, the time left and a short list of steps.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/screenshot-dark.png">
  <img src="images/screenshot-light.png" alt="A small panel with two tasks. One is 58% done with about 2 minutes left and shows its steps. The other is waiting for an answer. Beside it, an activity grid shows 29 days in a row." width="756">
</picture>

## Download

| Your computer | File | Size |
|---|---|---|
| Mac with an Apple chip (M1 or newer) | [Agent-Progress-Mac.dmg](https://github.com/tharani-venthan/agent-progress/releases/latest/download/Agent-Progress-Mac.dmg) | 2 MB |
| Windows 10 or 11, 64-bit | [Agent-Progress-Windows.exe](https://github.com/tharani-venthan/agent-progress/releases/latest/download/Agent-Progress-Windows.exe) | 2 MB |
| Ubuntu or Debian, 64-bit Intel or AMD | [Agent-Progress-Linux.deb](https://github.com/tharani-venthan/agent-progress/releases/latest/download/Agent-Progress-Linux.deb) | 3 MB |
| Other Linux, 64-bit Intel or AMD | [Agent-Progress-Linux.AppImage](https://github.com/tharani-venthan/agent-progress/releases/latest/download/Agent-Progress-Linux.AppImage) | 78 MB |

There is no version for older Intel Macs yet.

## Open it the first time

The app is not signed with a paid developer certificate, so your computer will warn you once.

**Mac**
1. Open the file and drag Agent Progress into Applications.
2. Open it. When the Mac blocks it, choose Done.
3. Go to System Settings, then Privacy & Security, scroll down and choose Open Anyway.

**Windows**
1. Run the file. If a blue "Windows protected your PC" box appears, choose More info, then Run anyway.
2. The ring sits near the clock. If you can't see it, choose the small arrow beside the clock.

The installer may download Microsoft's WebView2, which the app needs, if your PC doesn't have it.

**Linux**
1. Ubuntu or Debian: run `sudo apt install ./Agent-Progress-Linux.deb` in the folder you downloaded it to. Other Linux: allow the AppImage to run as a program, then open it.
2. Click the ring and choose Show progress. On GNOME you may need the AppIndicator extension to see the ring.

## What it does

- Shows the percent, the time left and the steps for each task. These are estimates, based on the agent's own list of steps.
- Tells you when an agent is waiting for your answer, and shows the question.
- Follows long background jobs, such as making an image, when they print a progress bar.
- Shows your activity and your streak when you hover over the ring. On Linux, find it at the bottom of the panel.
- Lets you switch each agent on or off.

It works with Claude Code (including the Code tab of the Claude desktop app), Codex, GitHub Copilot CLI, Hermes, OpenCode and Goose.

## Your privacy

- No login and no account.
- It reads the records these agents already keep on your computer, and never changes them.
- It never sends anything over the internet. Its own record holds counts and times, not your messages.

## What has been tested

- **Mac:** every button pressed on a real Mac, with real chats.
- **Linux:** both files opened and every button pressed on Ubuntu 22.04, in a virtual screen. Not yet tried on a real desktop.
- **Windows:** the app starts and reads tasks correctly in a Windows stand-in (Wine). Not yet tried on a real PC.
- **Copilot:** tested with made-up records only.

If something looks wrong, please [open an issue](https://github.com/tharani-venthan/agent-progress/issues).

This page holds the installers, not the source code. It is an independent project, not made by or linked to Anthropic, OpenAI, GitHub or the other agents' makers.
