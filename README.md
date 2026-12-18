# FMR-Net: A Frequency-inspired Lightweight Network for Skin Lesion Segmentation

FMR-Net is a lightweight encoder–decoder network that predicts a lesion probability map from a dermoscopic image. It separates regional information from fine details in the encoder and uses image-specific context to refine the lesion shape in the decoder.

> **Code availability**  
> We will release the source code in this repository upon acceptance of the manuscript.

## Architecture

```text
           ┌─────────── Skip connections ────────────┐
           │                                         ▼
Image → Encoder (FDSA) → Multi-scale bottleneck → Decoder → SGMR → Head → Lesion map
```

**Frequency-inspired Decoupled Semantic–Boundary Attention (FDSA).** Local averaging captures broad regional patterns. Subtracting the local average from the original feature map isolates finer variations, including lesion contours and texture. Separate branches process these features before fusion.

**Semantic-guided Morphological Reconstruction (SGMR).** The decoder compares local features with a global semantic reference derived from the same image. These differences guide morphological refinement around potential gaps, holes and irregular contours before prediction.

### Training objective

**Boundary-Aware Hybrid Optimization (BAHO)** combines Dice loss for regional overlap with focal loss for difficult pixels. Ambiguous boundary pixels receive more emphasis when they are hard to classify. Training uses segmentation masks without separate boundary annotations.

## Model complexity

| Input resolution | Parameters (M) | FLOPs (G) |
|:----------------:|---------------:|----------:|
| 256 × 256 | 0.06 | 0.07 |
