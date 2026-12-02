# yorishiro-tracking

The face and hand tracking models of [Yorishiro](https://github.com/koshizuow/yorishiro)'s tracking core
(`crates/tracking`), made from upstream files by Yorishiro's research tools (`research/`). The eye model's ncnn files
are small and kept in Yorishiro's git as well; the release workflow checks every file against Yorishiro's
`models/SHA256SUMS`.

## Releases

### yorishiro-tracking-v1

`yorishiro-tracking-v1.tar.gz`: the set first published as Yorishiro's own release `models-v1` (2026-11), the same
bytes, moved here. Unpacked, the files at these paths:

| File | What | Source and licence |
|---|---|---|
| `mediapipe/face_detector.onnx` | Face detector | MediaPipe Face Landmarker, Apache-2.0 |
| `mediapipe/face_landmarks.onnx`, `.ncnn.param`, `.ncnn.bin` | 478 face landmarks | MediaPipe Face Landmarker, Apache-2.0 |
| `mediapipe/face_blendshapes.onnx` | MediaPipe's blendshapes (mouth and jaw) | MediaPipe Face Landmarker, Apache-2.0 |
| `mediapipe/hands/palm_detection_full.*`, `hand_landmark_full.*` | Hand tracking | MediaPipe Hand Landmarker, Apache-2.0 |
| `core/fit.npz` | Landmarks to ARKit's 52 blendshapes, fit data | Computed from ICT-FaceKit, MIT (Copyright (c) 2020 USC Institute for Creative Technologies) |
| `eye_openness.onnx` | Eye openness | Yorishiro, Apache-2.0, trained only on renders of the ICT-FaceKit head |

How each was converted and checked: Yorishiro's `models/README.md` and `research/`.

## Licences

MediaPipe's models: Apache-2.0 ([LICENSE-MediaPipe-Apache-2.0.txt](LICENSE-MediaPipe-Apache-2.0.txt), the licence
text). ICT-FaceKit: MIT ([LICENSE-ICT-FaceKit.txt](LICENSE-ICT-FaceKit.txt)). Yorishiro's own eye model: Apache-2.0.
