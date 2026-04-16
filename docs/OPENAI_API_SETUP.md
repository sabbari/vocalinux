# OpenAI API Transcription Setup

This repository now supports a remote speech recognition engine named `openai_api`.
It uses OpenAI's audio transcription API instead of a downloaded local speech model.

## Step-By-Step Changes

1. Added `openai_api` as a valid speech engine in the CLI.
   File: `src/vocalinux/main.py`

2. Added config support for:
   - `openai_api_model_size`
   - `openai_api_key`
   - `stop_sound_guard_ms`
   File: `src/vocalinux/ui/config_manager.py`

3. Extended `SpeechRecognitionManager` to initialize a remote OpenAI transcription backend.
   File: `src/vocalinux/speech_recognition/recognition_manager.py`

4. Reused the existing segmented audio pipeline instead of changing the capture architecture.
   Each completed audio segment is converted to an in-memory WAV and sent to:

   ```text
   https://api.openai.com/v1/audio/transcriptions
   ```

5. Added support for these remote transcription models:
   - `gpt-4o-mini-transcribe`
   - `gpt-4o-transcribe`
   - `whisper-1`

6. Added language mapping for the remote API.
   Example mappings:
   - `auto` -> omit language
   - `en-us` -> `en`
   - `en-in` -> `en`

7. Updated the GTK settings dialog to support the remote engine.
   File: `src/vocalinux/ui/settings_dialog.py`

8. In the settings UI, added:
   - `OpenAI API` as an engine option
   - remote model choices
   - a masked API key field
   - remote-model info instead of download info

9. Skipped local model download behavior for `openai_api`.
   The remote engine is treated differently from Vosk, Whisper, and whisper.cpp because it does not require a local downloaded speech model.

10. Fixed the remote-engine readiness check.
    The first implementation exposed an existing local-model guard that incorrectly blocked `openai_api`. The readiness check was updated so the remote engine does not require a local model object.

11. Investigated and fixed the final-word cutoff bug during stop.
    The original stop path discarded about the last second of audio to avoid transcribing the stop sound. That clipped the final spoken word when the user released the key quickly.

12. Replaced the hard-coded tail trimming with a small configurable guard:
    - `stop_sound_guard_ms`
    - default: `200`

13. Removed the old behavior that cleared very small final buffers entirely.
    This preserves short utterances that previously could disappear on key release.

14. Updated and expanded tests covering:
    - config defaults and engine-specific model handling
    - CLI engine parsing
    - OpenAI API transcription path
    - settings application
    - stop-recognition guard behavior

15. Hardened `tests/test_config_manager.py` so it remains stable when other tests patch directory-creation functions.

16. Added a configurable text injection backend setting.
    File: `src/vocalinux/ui/config_manager.py`

17. Wired the saved backend into app startup so `TextInjector` is initialized with the configured preference.
    File: `src/vocalinux/main.py`

18. Extended `TextInjector` to support explicit backend selection for:
    - `auto`
    - `ibus`
    - `xdotool`
    - `wtype`
    - `ydotool`
    File: `src/vocalinux/text_injection/text_injector.py`

19. Preserved the old automatic behavior only for `auto`.
    In that mode the app still prefers IBus first, then falls back to session-appropriate tools.

20. Added strict compatibility checks for explicitly selected backends.
    Examples:
    - selecting `wtype` on X11 now fails clearly
    - selecting `ydotool` on X11 now fails clearly
    - selecting `xdotool` on pure Wayland now fails clearly
    - selecting `ibus` without an active/running IBus setup now fails clearly

21. Added a new `Text Injection Backend` combo box to the GTK settings dialog.
    File: `src/vocalinux/ui/settings_dialog.py`

22. Exposed all existing backend choices already implemented in code instead of only a subset.
    The GUI now shows:
    - `Auto`
    - `IBus`
    - `xdotool`
    - `wtype`
    - `ydotool`

23. Fixed the first implementation bug where backend changes in Settings were only saved to config and not applied to the already running app.

24. Added a live backend reload path from the settings dialog through the tray layer.
    Changing the backend now rebuilds the active `TextInjector` instance immediately instead of waiting for the next app launch.
    File: `src/vocalinux/ui/tray_indicator.py`

25. Updated focused tests for config defaults, injector backend selection, startup wiring, settings UI, and live backend reload hooks.

## Current Config Values

The active user config is stored in:

```bash
~/.config/vocalinux/config.json
```

The OpenAI-backed setup uses values like:

```json
{
  "speech_recognition": {
    "engine": "openai_api",
    "language": "auto",
    "model_size": "gpt-4o-mini-transcribe",
    "openai_api_model_size": "gpt-4o-mini-transcribe",
    "openai_api_key": "<your-api-key>",
    "stop_sound_guard_ms": 200
  },
  "text_injection": {
    "backend": "xdotool",
    "copy_to_clipboard": false
  }
}
```

## Local Development Launch

The local repo was launched directly from source using:

```bash
cd /home/fakhareddine/private/prive/vocalinux
PYTHONPATH=src .venv/bin/python -m vocalinux.main --debug
```

This ensures the app runs from the current repository instead of any older user-local install.

## Virtual Environment Notes

A repo-local virtual environment was created with system site packages enabled:

```bash
python3 -m venv .venv --system-site-packages
```

Additional packages installed into the venv for local execution and testing included:

```bash
.venv/bin/pip install pynput pytest pytest-timeout pytest-mock numpy pyaudio
```

`requests` was already available through the system Python environment used by the venv.

## Important Runtime Details

- The OpenAI engine does not use a local downloaded model.
- One extra fix was required so the app does not block recognition startup behind the old local-model readiness check.
- The stop path now trims only a small configurable audio tail instead of removing about one second of speech audio.
- Text injection backend choice is now configurable and can be switched live from Settings.
- Explicit backend choices are validated against the current session type instead of silently falling back.

## Test Verification

Focused tests were run with:

```bash
PYTHONPATH=src .venv/bin/pytest \
  tests/test_text_injector_ext.py \
  tests/test_recognition_manager_advanced.py \
  tests/test_recognition_manager_download_buffer.py \
  tests/test_recognition_manager_device_config.py \
  tests/test_config_manager.py \
  tests/test_main_args_deps.py \
  tests/test_recognition_manager_init.py \
  tests/test_settings_dialog.py -v
```

Result:

```text
330 passed, 1 warning
```

## Shell Helper

For convenience, a local shell alias was added to `~/.bashrc` on this machine:

```bash
alias vocalinux-dev='cd /home/fakhareddine/private/prive/vocalinux && PYTHONPATH=src .venv/bin/python -m vocalinux.main --debug'
```

This alias is user-machine setup only and is not part of the repository.
