# System Architecture & Mobile Integration (`ARCHITECTURE.md`)

## 1. System Pipeline
1. **Voice Input Capture:** Captures technician voice commands via local microphone stream and transcribes speech on-device.
2. **Domain Telemetry & Safety Engine:** Evaluates solar inverter alarms, MPPT string voltages, BESS state-of-charge, and enforces safety lockouts before allowing equipment restarts.
3. **Speech Normalization & Voice Output:** Formats technical units (`V DC`, `kWh`, `SoC %`) for clear spoken readout and supports immediate mid-speech interruption.

## 2. React Native / Android / iOS / Expo / Hermes Integration
- **Hermes JS Engine Compatibility:** The core telemetry state machine, safety rules, and unit formatting logic are pure JavaScript with zero DOM dependencies and execute directly inside React Native's Hermes engine.
- **Native Mobile Execution:** In an Expo / React Native build (`SDK 52+`), browser speech/runtime bindings map directly to `onnxruntime-react-native` (CoreML on iOS, NNAPI/XNNPACK on Android) and `expo-av` for low-latency 16 kHz audio capture and playback.
