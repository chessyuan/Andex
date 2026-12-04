# Andex · Codex for Android

**English** · [简体中文](README.zh-CN.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [हिन्दी](README.hi.md)

Andex is an independent AI coding assistant for Android phones and tablets. It runs the OpenAI Codex App Server on your device. Sign in with your ChatGPT account, open a project, and ask Codex to explain a function or edit a file. You can review the diff right on your phone.

**[Download the Android APK](https://github.com/chessyuan/Andex/releases/latest/download/Andex.apk)** · [Release notes and checksums](https://github.com/chessyuan/Andex/releases/latest)

## What you can do

| Task | How it works on Android |
| --- | --- |
| Read and edit code | Open the project name at the top of a chat to browse files, use the terminal, or review changes. Ask why a function behaves a certain way, then check the proposed fix line by line. |
| Chat on the go | Send text or attachments, or dictate a draft and edit it before sending. Chat history stays on the device. Choose from the models and reasoning levels available to your account. |
| Look up documentation | Query OpenAI developer documentation and Context7 from a chat. Andex includes 158 guides covering software development, frontend design, cloud platforms, data analysis, and research. |
| Review and schedule work | Start a read-only code review or schedule a recurring task. Choose its project and permitted tools. Android power management can affect when background tasks run. |
| Connect tools and services | Connect services that use the Model Context Protocol (MCP) in Settings. Grant access to shared files or photos when needed, and choose read-only, standard, or full access for each project. |
| Use voice input | Use system dictation, or download the Whisper Base model for offline transcription. The app interface is available in English and Simplified Chinese, with layouts for phones and tablets. |

## Install and start a project

1. Open `Andex.apk` on a 64-bit device running Android 10 or later. ARM64 phones and tablets and x86_64 Android environments are supported. If prompted, allow installation from the app you used to open the download.
2. Sign in to ChatGPT through the official sign-in flow. Model conversations and online documentation lookups require an internet connection.
3. Start a chat, or open a project and grant the file access you need. Try asking “How is this project organized?” before making your first edit.

The main APK includes project file operations and basic Android shell commands. A general Linux shell, Python, Node.js, Git, and on-device compilation require a separate Linux tool pack signed with the same key. The public release contains the main app.

To update, install the new APK over the version from the same distribution channel. Early internal-build users can keep their projects and chats by using their original update channel.

Andex is independently maintained. Codex and ChatGPT are OpenAI products. Third-party notices and applicable source archives are included in the APK and on the [release page](https://github.com/chessyuan/Andex/releases/latest).
