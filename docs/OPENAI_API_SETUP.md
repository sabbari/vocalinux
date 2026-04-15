# OpenAI API Transcription Setup

This repository now supports a remote speech recognition engine named `openai_api`.
It uses OpenAI's audio transcription API instead of a downloaded local speech model.

## What Changed

- Added `openai_api` as a speech engine option in the CLI, config manager, settings dialog, and recognition manager.
- Added support for storing `openai_api_key` and `openai_api_model_size` in the Vocalinux config.
- Reused the existing segmented audio capture flow and sent each speech segment to the OpenAI transcription API.
- Updated the settings dialog to:
  - show `OpenAI API` as an engine
  - show remote model choices
  - show a masked API key field
  - skip local model download handling for the remote engine
- Updated tests covering config, CLI parsing, recognition manager behavior, and settings application.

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
    "openai_api_key": "<your-api-key>"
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

## Important Runtime Detail

The OpenAI engine does not use a local downloaded model. One extra fix was required so the app does not block recognition startup behind the old local-model readiness check.

## Test Verification

Focused tests were run with:

```bash
PYTHONPATH=src .venv/bin/pytest \
  tests/test_config_manager.py \
  tests/test_main_args_deps.py \
  tests/test_recognition_manager_init.py \
  tests/test_recognition_manager_advanced.py \
  tests/test_settings_dialog.py -v
```

Result:

```text
165 passed, 1 warning
```

## Shell Helper

For convenience, a local shell alias was added to `~/.bashrc` on this machine:

```bash
alias vocalinux-dev='cd /home/fakhareddine/private/prive/vocalinux && PYTHONPATH=src .venv/bin/python -m vocalinux.main --debug'
```

This alias is user-machine setup only and is not part of the repository.
