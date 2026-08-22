# Diffusion / Flow 기반 이미지 생성 모델의 학습 원리

## 1. 전체 구조

이미지 생성 모델의 학습은 크게 다음 구조로 볼 수 있다.

```text
Image
  │
  ▼
VAE Encoder
  │
  ▼
Clean Latent
  │
  ├── Random Noise
  │
  ▼
Noisy Latent
  │
  │          Caption
  │             │
  │             ▼
  │        Text Encoder
  │             │
  │             ▼
  └────────► Text Embedding
                 │
                 ▼
          Diffusion / Flow Model
                 │
                 ▼
             Prediction
                 │
                 ▼
               Loss
                 │
                 ▼
             Gradient
                 │
                 ▼
          Weight / LoRA Update