# Perch models

Speech models that [Perch](https://github.com/sussyswimmer/Perch) downloads when someone turns on Dictation. They are not part of the Perch download, so only people who use dictation fetch them. Everything runs on the Mac; no audio leaves it.

## parakeet-ultra-1

| | |
|---|---|
| Release | [`parakeet-ultra-1`](https://github.com/sussyswimmer/perch-models/releases/tag/parakeet-ultra-1) |
| Asset | `parakeet-ultra-1.zip`, 555,020,915 bytes (632 MB unpacked) |
| SHA-256 | `1e340738ad600a7460ba74279311863674d18479bb70e0ecdc17539eb3dafb6d` |
| Model | Parakeet Ultra, Core ML, int8 encoder |
| Languages | 25: en, de, fr, es, it, pt, ru, uk, hr, sl, lv, lt, et, fi, sv, da, nl, pl, cs, sk, hu, ro, bg, el, mt |
| Runs with | [FluidAudio](https://github.com/FluidInference/FluidAudio) 0.18.6, `AsrModelVersion.ultra`, macOS 14 or later on Apple silicon |

The files are those of [FluidInference/parakeet-ultra-coreml](https://huggingface.co/FluidInference/parakeet-ultra-coreml) at commit `95eaa59a39d4394f047a4dc5cce480388a60d1b6`, unchanged, in one folder. Perch checks the SHA-256 above before it unpacks the archive.

## Credits and license

The model is licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/), the license of each work it comes from:

- [Parakeet TDT 0.6B v3](https://huggingface.co/nvidia/parakeet-tdt-0.6b-v3) by NVIDIA
- [Parakeet Ultra](https://huggingface.co/moondream/parakeet-ultra), a post-training of Parakeet TDT 0.6B v3, by moondream
- [The Core ML conversion](https://huggingface.co/FluidInference/parakeet-ultra-coreml) by FluidInference

This repository redistributes the converted model without changes.
