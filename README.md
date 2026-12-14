# Cheat Chat Master

A real-time AI assistant for video calls, interviews, presentations and meetings. It runs as a see-through overlay window, watches your screen, listens to the audio, and shows short, useful answers while you talk.

**Version:** 1.1.0

> [!NOTE]
> Use a recent version of Windows or macOS. Older versions have limited support. Linux works for testing only.

> [!TIP]
> The assistant answers what the _other person_ says. When testing it alone, play or say the question out loud as if you were the interviewer.

## Features

- **Live AI help** with Google Gemini (default), OpenAI, or Groq
- **Screen and audio capture**, so answers match what you see and hear
- **Profiles** for Interview, Sales Call, Meeting, Presentation, Negotiation and Exam
- **Custom instructions**: add your CV, job description or notes so answers fit your situation
- **See-through overlay** that stays on top and can be moved with the keyboard
- **Click-through mode**, so you can click the app behind the overlay
- **Session history** of past conversations, saved on your computer
- **Emergency erase**: one shortcut hides the window, clears data and quits
- **Custom shortcuts and themes** in Settings

## Getting started

### What you need

- [Node.js](https://nodejs.org/) 18 or newer
- A **Gemini API key** from [Google AI Studio](https://aistudio.google.com/apikey) (free), **or** an **OpenAI API key** from [platform.openai.com](https://platform.openai.com/api-keys)
- Permission for screen recording and microphone/system audio

### Install and run

```bash
npm install
npm start
```

### First use

1. Finish the short welcome screens.
2. Paste your Gemini API key on the main screen. Choose **Use OpenAI** or **Use Groq** to configure those providers.
3. Pick a profile and language, and add any custom instructions.
4. Click **Start Session** (or press `Ctrl+Enter`).
5. Move the window to a good spot. Answers appear as the conversation happens.

## Keyboard shortcuts

Windows/Linux shortcuts are shown. On macOS use `Cmd` instead of `Ctrl`, and `Option` for moving the window. You can change all of these in **Settings**.

| Action                                 | Shortcut                 |
| -------------------------------------- | ------------------------ |
| Show / hide the window                 | `Ctrl + \`               |
| Start session / ask about the screen   | `Ctrl + Enter`           |
| Move the window                        | `Ctrl + Arrow keys`      |
| Click-through on / off                 | `Ctrl + M`               |
| Previous / next answer                 | `Ctrl + [` / `Ctrl + ]`  |
| Scroll the answer                      | `Ctrl + Shift + Up/Down` |
| Emergency erase (hide, clear and quit) | `Ctrl + Shift + E`       |
| Send a typed message                   | `Enter`                  |

The buttons at the top-left of the window close (×), minimize (−) and hide (eye) the app.

## Audio capture

| Platform | How it works                                                                          |
| -------- | ------------------------------------------------------------------------------------- |
| Windows  | System audio through loopback capture                                                 |
| macOS    | System audio through [SystemAudioDump](https://github.com/Mohammed-Yasin-Mulla/Sound) |
| Linux    | Microphone only                                                                       |

## Where your data is stored

Everything stays on your computer, in this folder:

| OS      | Location                                                 |
| ------- | -------------------------------------------------------- |
| Windows | `%APPDATA%\cheat-chat-master-config`                     |
| macOS   | `~/Library/Application Support/cheat-chat-master-config` |
| Linux   | `~/.config/cheat-chat-master-config`                     |

It holds your settings, shortcuts, API keys (`credentials.json`) and session history (`history/`). To remove everything, use **Settings → Delete all data**, or delete the folder.

Your screen images, audio and messages are sent to the AI provider you chose (Google, OpenAI, or Groq) to produce answers.

## Building installers

```bash
npm run make
```

Installers are written to `out/`. The build creates a Windows installer (Squirrel), a macOS DMG, and Linux DEB, RPM and AppImage packages, depending on the system you build on.

## Project layout

```
src/
  index.js            Electron main process
  preload.js          Bridge between the window and the main process
  storage.js          Settings, keys and history on disk
  index.html          App window
  components/         Interface (Lit web components)
  utils/              AI providers, window, shortcuts, audio
  assets/             Icons, libraries and the macOS audio helper
forge.config.js       Packaging settings
```

## Development

- Format code before committing: `npx prettier --write .`
- There's no linter or test suite yet.
- Local AI (offline models) is turned off for now. To turn it back on, set `LOCAL_AI_ENABLED` to `true` in `src/components/views/MainView.js` and remove the `'local'` fallback in `handleStart()` in `src/components/app/CheatChatMasterApp.js`.

## Credits and license

Cheat Chat Master is based on [cheating-daddy](https://github.com/sohzm/cheating-daddy) by sohzm and is released under the **GPL-3.0** license. See [LICENSE](LICENSE).
