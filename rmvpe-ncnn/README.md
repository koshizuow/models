# rmvpe-ncnn

RMVPE (Wei et al., 2023, "RMVPE: A Robust Model for Vocal Pitch Estimation in Polyphonic Music"), a vocal pitch
estimator, as an ncnn network for CPU inference. Kotone uses it to find the pitch of a take.

## Releases

### rmvpe-ncnn-v1

- **Weights**: `rmvpe.pt` of the RVC project, https://huggingface.co/lj1995/VoiceConversionWebUI (licence: MIT),
  SHA-256 `6d62215f4306e3ca278246188607209f09af3dc77ed4232efdd069798c4ec193`. Half-precision, about 90 million
  parameters.
- **Conversion**: Kotone's `tools/export_rmvpe_ncnn.py`
  ([at 80244f1](https://github.com/koshizuow/kotone-pitch-editor/blob/80244f1/tools/export_rmvpe_ncnn.py)): the
  network from RVC's `rmvpe.py` loads the weights unchanged, is traced with TorchScript at 320 and 640 mel frames
  (so the frame axis stays free) and converted with pnnx. Input `in0`: a log-mel spectrogram, 128 bands by N frames
  (16 kHz, 10 ms hop); output `out0`: the 360-bin pitch salience per frame. The pnnx version was not recorded.
- **Check**: against PyTorch on the mel of a 211 s vocal take, the salience differs by at most 0.0014 and the
  decoded pitch by at most 0.09 cent (ncnn 1.0.20261020, CPU).
- **Files**: `rmvpe.ncnn.param`, `rmvpe.ncnn.bin` (weights stored as fp16), `LICENSE-RVC.txt`, `SHA256SUMS`.

## Licence

MIT, from the RVC project: [LICENSE-RVC.txt](LICENSE-RVC.txt) (the Hugging Face repository of the weights is tagged
MIT; this is the RVC project's licence text and copyright notice). RMVPE's reference code is Apache-2.0
(https://github.com/Dream-High/RMVPE); the weights are RVC's.
