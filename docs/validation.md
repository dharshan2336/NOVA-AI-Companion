# Validation and test record

## Automated test suite

Run from the repository root with the project virtual environment active:

```bash
pytest
```

The suite is configured by `pytest.ini` and the shared fixtures are in `tests/conftest.py`. Tests that need a database redirect it to a temporary location.

## Manual checks

| Area | Command / check | Evidence to record |
|---|---|---|
| Dependencies | `python scripts/verify_dependencies.py` | Python version and installed / missing modules |
| App startup | `python run_server.py` | Startup log and reachable dashboard |
| API health | Open `/health` and `/status` | HTTP status and JSON response |
| Conversation | `python run_nova.py --chat` | Ollama model responds |
| Laptop voice | `python run_nova.py --voice` | Microphone capture, transcription and audio playback |
| Vision | `python run_nova.py --vision` | Detection output for generated test frame |
| Face | `python run_nova.py --face` | Face-processing output using test input only |
| ESP32 simulator | `python run_nova.py --esp32` | Simulator request and response |
| Firmware | Flash active sketch and inspect serial output | Camera, microphone, OLED, Wi-Fi and HTTP checks |
| End-to-end | `python run_nova.py --full` | Successful orchestrator turn and latency |

## Status convention
Record checks as **Not run**, **Passed**, **Failed** or **Blocked**. Include the date, operating system, Python version, dependency versions, test command and relevant output. Do not mark a check as passed based only on the presence of test code.

## Known verification gaps

- The source archive's `data/test_results.txt` contained progress characters only and no test summary or exit code; it is not retained as a test result.
- Physical camera, microphone, OLED and network behaviour must be checked on the actual ESP32-S3-N16R8 hardware.
- The active firmware does not currently configure a TTP223 touch input.
- Runtime model performance depends on the laptop CPU/GPU and installed model versions.
