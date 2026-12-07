# ThakooVoiceChat for Windows

Companion app for the **Thakoo Voice Chat** World of Warcraft addon: voice dictation in chat, and /say and /yell read aloud with a voice for each race and sex.

Everything runs on your own computer: no account, no internet connection, nothing is sent anywhere (unless you turn on the optional ElevenLabs voices, see below).

## Download

On the [latest release](https://github.com/Thakooo/ThakooVoiceChatWindows/releases/latest) page, under **Assets**, download **ThakooVoiceChat-App-for-Windows-3.0.0.zip**.

Ignore the two "Source code" files: GitHub adds them automatically, they don't contain the app.

## Install

1. Extract the ThakooVoiceChat folder somewhere you will keep it, for example in Documents (not in Program Files).
2. Double-click `ThakooVoiceChat.exe`. If Windows warns you because the app isn't signed, click **More info**, then **Run anyway**.
3. A message confirms the installation: the app adds itself to the Start menu and to Windows startup. It stays hidden until World of Warcraft runs, then its icon shows up near the clock.
4. Install the **Thakoo Voice Chat** addon from CurseForge and type `/tvc` in game.
5. Play in windowed or windowed fullscreen mode.

## Optional: ElevenLabs voices

For more natural voices, you can use your own ElevenLabs account. ElevenLabs charges per character read and bills you directly; their free plan lets you try it.

1. Create an API key on ElevenLabs with the Text to Speech, Voices (read) and User (read) permissions.
2. Right-click the app's icon near the clock, choose **ElevenLabs voices...**, paste the key, tick **Read /say and /yell with ElevenLabs**, and pick a voice per race if you like.

The key is stored encrypted for your Windows account. Messages read aloud are then sent to ElevenLabs over the internet. Without internet or credits, the local voices take over.

## Requirements

Windows 10 or 11 (64-bit), a microphone, about 1.5 GB of disk space. Runs on the processor: no graphics card needed.

## Uninstall

Right-click the app's icon near the clock (shown while WoW runs, or for one minute after starting the app from the Start menu), choose **Uninstall**, then delete the ThakooVoiceChat folder.

## Licences

The app bundles AutoHotkey, Python, sherpa-onnx and speech models under their own licences: see `THIRD-PARTY-NOTICES.txt` in the zip.

## Support

[Buy me a coffee](https://buymeacoffee.com/thakoo)
