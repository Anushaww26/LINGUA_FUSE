# LINGUAFUSE — implementation notes for website maintainers

## Forward path (as implemented)
1. `_audio()` loads padded waveform batches and runs the configured audio backbone with hidden states enabled.
2. A learned softmax over backbone hidden-state layers forms the acoustic sequence; LayerNorm + linear projection map it to `d_model`.
3. If `use_e2v` and a batch feature tensor are present, Emotion2Vec features are linearly interpolated to the backbone frame length, projected, and added.
4. A Conformer processes the sequence. The CTC character head is applied to the Conformer output.
5. If text is enabled, the text encoder output is projected. Audio-to-text and text-to-audio `MultiheadAttention` modules update the streams.
6. Audio uses attentive statistics pooling (attention-weighted mean and standard deviation); text uses mask-aware mean pooling.
7. `fusion.mode == "reliability"` computes unimodal logits and reliability cues, then softmaxes two modality weights. Otherwise, a sigmoid feature gate blends pooled representations.
8. The fused vector is LayerNormed and sent to emotion, VAD and supervised-contrastive heads.

## Training losses
- Cross entropy is always used.
- CTC, VAD MSE, SupCon (label or VAD-aware), and unimodal CE are optional via configuration weights.
- CTC uses the normalised transcript character targets; VAD masks NaN target dimensions; VAD-aware SupCon uses shared available VAD dimensions.

## Evaluation protocol
For test session `s`, validation session is `s % 5 + 1`; training excludes both sessions. The held-out test session is evaluated in multimodal mode and, when text is enabled, audio-only inference mode. `evaluate.py` supports target-corpus ensemble zero-shot inference and optional few-shot prototypes.

## Important qualification
The website diagram is a high-level map of the actual forward path. Some details depend on YAML configuration flags and the selected pretrained checkpoints. Those YAML files were absent from the supplied archive.
