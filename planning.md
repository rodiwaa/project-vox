# perficio #2026
v2 of previous half baked solution, 
# outline 
- train slm for edge devices
- training for personalisation
  - integrate w apps
  - get summaries
  - vox enabled
  - receive calls in P vox
    - transcribe
    - get details
      - caller?
      - purpose
      - ham/ spam


## lessons learnt from last itern
- local model burns phones. avoid
- break into smaller, multiple agents to keep tokens in check
- better than llama.cpp

## word-cloud/ thots/ scratchpad
Quantized wav2vec2 or Whisper tiny
Very small model	Distilled wav2vec2
Real-time detection	| YAMNet or small CNN
< 500 samples	Use transfer learning only