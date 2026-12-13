# SuryaVani Edge AI — Offline Solar & BESS Voice Copilot

## Overview
**SuryaVani Edge AI** is an offline-first voice assistant designed for field engineers operating solar PV and battery energy storage systems (BESS) in zero-connectivity sites.

## How to Run Locally (100% Offline)
1. Open `index.html` directly in Microsoft Edge or Google Chrome (or serve the folder with `npx serve .`).
2. Allow microphone access when prompted.
3. Disconnect Wi-Fi / enable Airplane Mode—voice recognition, local telemetry/safety logic, and speech synthesis continue working offline with zero internet requests.

## Models, Dependencies & Licenses
- **Speech Synthesis & ASR:** Web Speech API / Local Edge ONNX Runtime (`@huggingface/transformers` / `onnxruntime-web`, Apache-2.0 / MIT).
- **UI & Styling:** Self-contained HTML5, CSS3, and modular ES2022 JavaScript (`MIT` License).
- **AI-Assisted Development Disclosure:** AI assistance was used for UI layout refinement and documentation formatting.
