<div align="center">

English · **[Русский](README.ru.md)**

# crux.

**Your idea, in words.**

Dictation for Mac. Hold a key, say what you think, and the text appears wherever your cursor is.
Speech is recognised right on your Mac: no subscription, and your voice is never sent to someone else's server.

<a href="https://github.com/koffcheck/crux-dictation/releases/latest/download/crux.dmg">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/images/download-dark-en.svg">
    <img alt="Download crux for Mac" src="docs/images/download-light-en.svg" height="64">
  </picture>
</a>

One file, ready to install. For Macs with an Apple chip (M1 or later) and macOS 13 or later.<br>
Version 0.2.0 (110) · [What's new](https://github.com/koffcheck/crux-dictation/releases/latest)

[Install](#install) · [First run](#first-run) · [Features](#features) · [Models](#models) · [FAQ](#faq)

</div>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/workspace-dark-en.png">
  <img alt="crux main window: dictations, tags, model picker and the Dictate button" src="docs/images/workspace-light-en.png">
</picture>

## Install

**You need** a Mac with an Apple chip (M1, M2, M3, M4 or later) and macOS 13 Ventura or later. To check: Apple menu  → About This Mac, the "Chip" line should start with "Apple".

1. **[Download crux](https://github.com/koffcheck/crux-dictation/releases/latest/download/crux.dmg)**. The file `crux.dmg` appears in your Downloads folder.
2. Open `crux.dmg` and drag **crux** into **Applications**.
3. Open crux from Applications or with Spotlight (⌘ Space, type "crux").

**If macOS says it cannot verify the app.** This version is not yet signed with an Apple certificate, so macOS stops it on the first launch. You only need to do this once:

1. Close the warning with "Done".
2. Open **System Settings → Privacy & Security**.
3. Scroll down to the message about crux, click **"Open Anyway"** and confirm with your password or Touch ID.

After that crux opens normally, and its icon appears in the menu bar at the top of the screen.

## How it works

1. **Put the cursor** where you want the text: an email, a note, a chat, a document.
2. **Hold the hotkey** (⌥ Space by default) and speak.
3. **Release the key.** crux recognises your speech, adds punctuation and inserts the text.

For long dictation there is a start-and-stop mode: one press starts recording, the next one ends it. A recording can run for up to two hours.

If the text cannot be inserted, it stays on the clipboard and in crux's history, so you can paste it with ⌘V.

## First run

On the first launch crux shows a short setup on a single screen.

<img alt="First run: permissions, model and hotkey" src="docs/images/onboarding-en.png">

1. **Allow microphone.** macOS asks whether crux may use the microphone: click "Allow".
2. **Allow text insertion.** System Settings opens a list of apps (Accessibility; on newer macOS versions the list may have a different name). Turn on the switch next to **crux**. crux restarts by itself so the permission takes effect.
3. **Choose a recognition model.** Click "Offline — turbo" (recommended) or "Offline — fast" for older Macs. The model downloads once (574 or 190 MB); after that crux works offline.
4. **Choose a hotkey:** ⌥ Space, Right Option or Fn.
5. Click **"Go to app"**, put the cursor in any app and try it.

If you close the setup early, crux reminds you about the model and permissions with banners in the main window.

## Features

| | |
| --- | --- |
| **Works offline** | Once a model is downloaded, everything is recognised on your Mac |
| **Two local models and the cloud** | Turbo and Fast on your Mac; Groq in the cloud with your own key if you want it even faster |
| **Punctuation** | The model adds punctuation and capital letters; a question mark can follow your intonation |
| **Personal vocabulary** | Up to 100 names and terms that must be spelled right |
| **Voice commands** | "Undo that" removes the last insertion; "new line" and "new paragraph" work inside a dictation |
| **Filler words** | "Um", "uh", "like" and "you know" are removed when they add nothing |
| **History and search** | The last 20 dictations for 5 days (change it in Settings → Storage), and tagged ones without limit; search, copy, recognise again |
| **Recordings are not lost** | If the Mac goes to sleep, crux quits or crashes while you speak, the recording is saved as a card in the history, and you can recognise it later |
| **Tags** | Your own tags in nine colours, drag-and-drop cards, a filter in the sidebar |
| **Paste again** | ⌃⌥V or "Paste last" in the menu bar inserts the last text again |
| **Statistics** | How many words you dictated and how much time you saved. Only numbers are kept, never text |
| **Appearance** | Light, dark and system themes, text size, six styles of the dictation panel |
| **Languages** | Interface in English, Russian and Chinese; dictation in 14 languages or automatic detection |

<img alt="Two cards per row with tags in the sidebar" src="docs/images/grid-en.png">

## Models

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/models-dark-en.png">
  <img alt="Model choice: Turbo installed and selected, Fast available to download" src="docs/images/models-light-en.png">
</picture>

| Model | Size | Word errors (Russian / English) | Memory | Best for |
| --- | --- | --- | --- | --- |
| **Turbo** | 574 MB | 2.8% / 4.1% | 0.8 GB | Everyone: the most accurate |
| **Fast** | 190 MB | 9.0% / 5.5% | 0.5 GB | Older or slower Macs: 3–4 times faster |
| **Groq** | — | — | — | Needs internet and your own Groq key; audio goes to Groq |

The numbers come from our own test on 50 Russian and 50 English phrases. You can download, delete and switch models in **Settings → Recognition**.

## Privacy

- **Local models:** your voice and text never leave your Mac.
- **Groq:** only with your own key. Then audio and your personal vocabulary are sent to Groq, and the key is kept in the macOS keychain.
- **History and recordings** stay in the app's protected folder on your Mac and can be deleted in Settings.
- **No analytics:** crux sends nothing to its developer. It only goes online to download models (Hugging Face) and to Groq if you turned it on.
- crux runs in the macOS App Sandbox: it does not read other apps' windows and inserts text through the clipboard and ⌘V.

## FAQ

**I press the hotkey and nothing happens.**
Check that crux is switched on in the Accessibility list in System Settings. If it already is, turn it off and on again, then come back to crux. ⌥ Space works even without this permission.

**The text was recognised but not inserted.**
It is on the clipboard: press ⌘V. This happens when crux's own window or a password field was in front at that moment. Also check the text insertion permission.

**It says "Download a recognition model".**
No model has been downloaded yet. Click Turbo or Fast in the banner at the top of the main window; you need internet while it downloads.

**The Mac fell asleep or crux closed in the middle of a dictation.**
Open crux: the recording is in the history as a card. Recognise it again from the card's "…" menu.

**Recognition is slow.**
Try the Fast model in Settings → Recognition. On a Mac with 8 GB of memory, close heavy apps while dictating.

**How do I update crux?**
[Download the latest version](https://github.com/koffcheck/crux-dictation/releases/latest/download/crux.dmg), open the file and drag crux into Applications again, choosing "Replace". Models, history and settings are kept.

**How do I uninstall crux?**
Quit it from the menu bar icon → "Quit", then drag crux from Applications to the Trash. To also remove models and history, delete the folder `~/Library/Containers/com.antonsannikov.crux`.

**Found a bug?** Open an [issue](https://github.com/koffcheck/crux-dictation/issues/new/choose) with your macOS version, Mac model, the recognition model you use and the steps to reproduce it. Look through the diagnostic summary from Settings before you attach it: it contains technical details and file paths.

## Third-party components

crux uses [whisper.cpp](https://github.com/ggml-org/whisper.cpp) with OpenAI's Whisper models, [ONNX Runtime](https://github.com/microsoft/onnxruntime) with the [Silero VAD](https://github.com/snakers4/silero-vad) speech detector, [SentencePiece](https://github.com/google/sentencepiece) and a punctuation model. Their licences are in [LICENSES](LICENSES).
