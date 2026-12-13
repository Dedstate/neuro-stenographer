# Neuro-Stenographer

An Android app that turns Russian-language audio recordings into speaker-labeled transcripts with timestamps. The entire speech-processing pipeline runs on the device, with model weights bundled in the APK.

Developed for the **Nuclear IT Hack** Neuro-Stenographer challenge.

[Russian README](README.ru.md) · [Build guide](docs/BUILD.md) · [Architecture](docs/ARCHITECTURE.md) · [Demo](docs/DEMO.md) · [Test results](docs/TEST_RESULTS.md)

[![Android build](https://github.com/Dedstate/neuro-stenographer/actions/workflows/android.yml/badge.svg)](https://github.com/Dedstate/neuro-stenographer/actions/workflows/android.yml)

## Features

| Feature | Implementation |
| --- | --- |
| Audio import | Android file picker for WAV, MP3, and M4A |
| Speech recognition | GigaAM v2 CTC INT8 |
| Speaker diarization | pyannote segmentation and 3D-Speaker embeddings |
| Timestamps | Start and end times in milliseconds |
| Readable text | Punctuation and capitalization with RUPunct_small |
| Export | JSON conforming to the challenge schema |
| Persistence | Last successful transcript available after restart |

The current app accepts recordings up to 10 minutes or 512 MiB. Microphone recording is not implemented. Compressed-format decoding depends on device support.

## Try it

1. Download the APK from the [latest successful Android build](https://github.com/Dedstate/neuro-stenographer/actions/workflows/android.yml), if an artifact is available, or build it from source.
2. Install on Android 8.0 or later (ARM64 or x86_64). Allow approximately 1.5–2 GB of free storage.
3. Enable airplane mode, import a recording, and wait for the transcript.
4. Export the result as JSON.

A [short sample recording](artifacts/test_audio/dialogue.wav) and the [demo checklist](docs/DEMO.md) are included. The app does not request the INTERNET permission.

## Architecture

Audio passes through diarization, speech recognition, and punctuation restoration in sequence. Diarization resources are released before recognition; ASR processes segments of up to 20 seconds to limit the size of individual inference calls.

| Stage | Model | Approximate weights |
| --- | --- | ---: |
| ASR | GigaAM v2 CTC INT8 | 226 MiB |
| Segmentation | pyannote segmentation 3.0 | 5.7 MiB |
| Speaker embeddings | 3D-Speaker ERes2Net | 37.8 MiB |
| Punctuation | RUPunct_small INT8 | 27.6 MiB |

Sherpa-ONNX 2.0.1 handles ASR and diarization. The ONNX Runtime Java JNI bridge targets the bundled Sherpa 1.28.2 runtime. Punctuation restoration checks that the original word sequence is preserved.

See the [architecture guide](docs/ARCHITECTURE.md) and [third-party model notices](docs/THIRD_PARTY.md) for details.

## Output format

Illustrative JSON:

```json
{
  "transcript": [
    {
      "speaker_id": "speaker_1",
      "start_ms": 1250,
      "end_ms": 4380,
      "text": "Добрый день!"
    }
  ]
}
```

Speaker IDs are local to a recording. The app does not identify individuals or link speakers across meetings. See the [JSON contract](docs/PROTOCOL.md).

## Build from source

Requirements: JDK 17 or 21, Python 3.11+, Android SDK 35, and `readelf` from binutils.

```bash
python3 scripts/prepare_models.py
./gradlew :app:testDebugUnitTest :app:lintDebug :app:assembleDebug
python3 scripts/check_apk.py android/app/build/outputs/apk/debug/app-debug.apk
```

The APK is written to `android/app/build/outputs/apk/debug/app-debug.apk`. Models are downloaded during development and included as app assets; model weights and native libraries are pinned by SHA-256. Open `android/` in Android Studio.

## Validation and limitations

The original validation includes 15 JVM tests, six Python tests, APK integrity checks, and an Android smoke-test procedure for model loading and inference. A user export of a five-minute recording contained 68 segments ending at 299.967 seconds.

That export also contained 15 speaker IDs, including changes within a monologue. Speaker separation remains a major quality limitation. WER, DER, on-device speed, and peak memory on a 4 GB device have not yet been measured. Build checks do not replace these measurements.

[Detailed test results](docs/TEST_RESULTS.md) · [Known limitations](docs/LIMITATIONS.md)

## Repository

| Path | Contents |
| --- | --- |
| [android/](android/) | Android app and tests |
| [scripts/](scripts/) | Model preparation and artifact checks |
| [docs/](docs/) | Technical documentation and demo instructions |
| [artifacts/](artifacts/) | Sample audio and validation evidence |
| [experiments/](experiments/) | Earlier prototypes |

The original Russian-language challenge materials and technical documentation remain available. See [CONTRIBUTING.md](CONTRIBUTING.md) for development guidance.
