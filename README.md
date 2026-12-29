# NERO AI — Native Android Sinhala Voice Assistant

Native Android application built with **Kotlin** and **Jetpack Compose** (`compileSdk = 35`, `minSdk = 26`).

## Features Included
1. **Assistant Name:** Nero (`NERO AI`)
2. **Wake Word:** `"Hey Nova"` (`හේයි නෝවා`) — recognized inside voice/text commands today, with pluggable `WakeWordEngine` + `WakeWordForegroundService` prepared for future always-on offline detection.
3. **Sinhala Language (`si-LK`):** Uses Android's native `SpeechRecognizer` (`RecognizerIntent.EXTRA_LANGUAGE = "si-LK"`) and native `TextToSpeech` with strict availability diagnostics.
4. **Futuristic Dark Blue UI:** Deep obsidian surfaces, cyan/blue radial glow animations, and a large reactive microphone button driven by real `onRmsChanged` audio levels.
5. **Friendly Sri Lankan Sinhala Responses:** Local `NeroAssistantEngine` with natural greetings, time/date, help, and voice command parsing (Sinhala Unicode, Singlish, and English).
6. **Conversation History:** Persisted locally with **Room** SQLite (`NeroDatabase`), including replay-voice, delete single item, and clear-all confirmation.
7. **Honest Android Actions with User Permission:**
   - Open installed apps (`PackageManager.queryIntentActivities` with Android 11+ `<queries>`)
   - Set alarms (`AlarmClock.ACTION_SET_ALARM`, keeping Clock UI visible so you confirm it saved)
   - Set timers (`AlarmClock.ACTION_SET_TIMER`)
   - Open phone dialer (`Intent.ACTION_DIAL`, never auto-calls without confirmation)
   - Web search & Android Settings shortcuts
   - Flashlight toggle confirmed exclusively via `CameraManager.TorchCallback`
   - Never claims an action succeeded if Android has not confirmed it.
8. **Settings Screen:** Backed by **Jetpack DataStore Preferences** for language, speech rate, pitch, auto-speak, action confirmation gate, TTS voice pack checks/installation, and future wake-word preferences.

## How to Open & Build in Android Studio
1. Copy the `NERO_AI_Android` folder to your computer (or download it from the source browser).
2. Open **Android Studio** (Ladybug / 2024.2+ recommended) and select **Open** -> choose `NERO_AI_Android`.
3. Let Gradle sync (ensure **JDK 17** is configured in *Settings -> Build, Execution, Deployment -> Build Tools -> Gradle*).
4. Connect a real Android phone (recommended for microphone, Sinhala TTS/STT, and flashlight testing) and click **Run**.

## Sinhala Speech & TTS Notes on Android Phones
- Ensure **Google** / **Speech Recognition & Synthesis from Google** is installed and updated.
- To enable Sinhala voice output (if missing on your device), open **Nero -> Settings -> Install / Download Voice Data** or Android's **Text-to-Speech settings** and download Sinhala (`si-LK`) voice data if available for your engine.
- If Sinhala TTS is unavailable, Nero honestly displays the text reply and lets you know voice data is missing instead of pretending audio played.

## Future Wake-Word Integration ("Hey Nova" / හේයි නෝවා)
Swap `PendingWakeWordEngine()` in `NeroApplication.kt` with a concrete offline KWS engine implementing `WakeWordEngine` (e.g., Picovoice Porcupine, openWakeWord, Sherpa-ONNX, or a custom TFLite model). `WakeWordForegroundService` is already configured with `foregroundServiceType="microphone"` and notification controls.
