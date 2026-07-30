---
title: RapidOCR
created: "2026-07-27T19:00:00.000Z"
modified: "2026-07-27T19:00:00.000Z"
tags:
  - ocr
  - pdf-conversion
  - tools
  - python
  - dsa-document-management
---

RapidOCR is a cross-platform OCR library that converts PaddleOCR's models into ONNX format for portable, framework-agnostic inference. It is the **preferred OCR backend** for [[PyMuPDF4LLM]] when installed, providing superior text detection in complex layouts.

- **GitHub**: [RapidAI/RapidOCR](https://github.com/RapidAI/RapidOCR)
- **Documentation**: [rapidai.github.io/RapidOCRDocs](https://rapidai.github.io/RapidOCRDocs/main/)
- **PyPI (legacy split)**: [rapidocr-onnxruntime](https://pypi.org/project/rapidocr-onnxruntime/)
- **PyPI (unified, recommended)**: [rapidocr](https://pypi.org/project/rapidocr/)
- **License**: Apache-2.0

## Lineage and Architecture

RapidOCR originated from the observation that [PaddleOCR](https://github.com/PaddlePaddle/PaddleOCR), while accurate, has a heavy dependency on the full PaddlePaddle framework. The RapidAI project converts PaddleOCR's trained models into the widely-compatible **ONNX format**, enabling deployment through multiple inference engines:

- **ONNX Runtime** (default, cross-platform CPU/GPU)
- **OpenVINO** (Intel hardware)
- **TensorRT** (NVIDIA GPU, highest performance)
- **PaddlePaddle** (original runtime, still supported)
- **MNN** (mobile/edge)
- **PyTorch** (development/debugging)

This multi-engine approach allows the same OCR models to run on everything from cloud servers to mobile devices without retraining.

## OCR Pipeline

RapidOCR implements a three-stage pipeline:

1. **Text Detection** (DB — Differentiable Binarization): Locates text regions in the image, producing bounding boxes
2. **Text Orientation Classification** (optional): Determines if detected text lines are rotated, and corrects them
3. **Text Recognition** (CRNN — Convolutional Recurrent Neural Network): Reads the characters within each detected bounding box

Model variants are available:
- **Mobile models**: Smaller, faster, suitable for CPU inference
- **Server models**: Larger, more accurate, benefit from GPU acceleration

## Package Situation

### Current recommended: `rapidocr`

The unified `rapidocr` package is now the recommended installation path. It supports multiple inference engines through a single interface:

```bash
pip install rapidocr onnxruntime
```

### Legacy: `rapidocr_onnxruntime`

The older split package `rapidocr_onnxruntime` (v1.4.4) is what [[PyMuPDF4LLM]]'s documentation references. It is gradually being deprecated in favor of the unified package but remains functional:

```bash
pip install rapidocr_onnxruntime
```

Dependencies: `onnxruntime` ≥1.7.0, `opencv-python` ≥4.5.1.48, `numpy` ≥1.19.5, `shapely` ≥1.7.1 (≠2.0.4), `pyclipper` ≥1.2.0, `pillow`, `pyyaml`, `six`, `tqdm`.

## Role in PyMuPDF4LLM

PyMuPDF4LLM's OCR plugin system includes five built-in adaptors. RapidOCR appears in three of them:

| Plugin | Engines | When selected |
|---|---|---|
| `rapidtess_api` | RapidOCR + Tesseract | **Priority 1**: Both installed. RapidOCR detects bounding boxes, Tesseract recognizes text. Combines RapidOCR's detection strength with Tesseract's recognition accuracy. |
| `rapidocr_api` | RapidOCR only | **Priority 3**: RapidOCR installed, Tesseract not. RapidOCR handles both detection and recognition. |
| `paddletess_api` | PaddleOCR + Tesseract | **Priority 2**: PaddleOCR + Tesseract installed (no RapidOCR). |

### Why RapidOCR + Tesseract hybrid works well

- **RapidOCR excels at detection**: Its DB model is particularly good at finding text bounding boxes in images with complex backgrounds (academic papers with figures, tables, multi-column layouts)
- **Tesseract excels at recognition**: Its character-level accuracy on clean text regions is excellent, especially for Latin-script languages
- **Combined result**: Better overall accuracy than either engine alone, while reducing processing time since each engine does what it does best

### Using RapidOCR explicitly

```python
import pymupdf4llm
from pymupdf4llm.ocr import rapidocr_api

md = pymupdf4llm.to_markdown(
    "scanned-paper.pdf",
    ocr_function=rapidocr_api.exec_ocr,
)
```

### Using the hybrid RapidOCR + Tesseract plugin

```python
from pymupdf4llm.ocr import rapidtess_api

md = pymupdf4llm.to_markdown(
    "mixed-document.pdf",
    ocr_function=rapidtess_api.exec_ocr,
    force_ocr=True,
)
```

## Hardware Utilization

RapidOCR's ONNX Runtime backend automatically detects available hardware acceleration:

- **CPU**: Default, always available. Sufficient for most document conversion workloads. Mobile models are optimized for CPU inference.
- **CUDA**: If `onnxruntime-gpu` is installed and a compatible NVIDIA GPU is present. Server models benefit more from GPU acceleration.
- **DirectML**: On Windows 10+ with DirectX 12 GPU.
- **CANN**: On Huawei Ascend NPU platforms.

**Important note**: OCR workloads often process images of **dynamic shapes** (varying page sizes, text region sizes). GPU acceleration benefits are less predictable with dynamic shapes compared to fixed-size inference. For typical academic paper conversion, CPU inference with mobile models provides a good balance of speed and accuracy.

## Performance Considerations

- **Detection is the bottleneck**: Text detection (finding bounding boxes) is more computationally expensive than recognition (reading characters within known boxes). This is why the hybrid approach (RapidOCR detects, Tesseract recognizes) can be faster than RapidOCR doing both.
- **Image size matters**: Very high-resolution scans slow down detection quadratically. Pre-scaling to ~150-300 DPI typically provides the best accuracy/speed tradeoff.
- **Batch processing**: For large document collections, consider processing pages in parallel using Python's `multiprocessing` module, as each page's OCR is independent.

## Docker Support

RapidOCR provides Docker development environments for all supported inference engines:

```bash
# Build and test with ONNX Runtime (CPU)
make build-onnxruntime-cpu
make test-onnxruntime-cpu

# Or with GPU acceleration
make build-onnxruntime-gpu
make test-onnxruntime-gpu
```

See the [Docker documentation](https://github.com/RapidAI/RapidOCR/tree/main/docker) for GPU configuration and troubleshooting.

## Custom Models

RapidOCR supports loading custom ONNX models for detection and recognition:

```python
from rapidocr_onnxruntime import RapidOCR

engine = RapidOCR(
    det_model_path="path/to/custom_det.onnx",
    rec_model_path="path/to/custom_rec.onnx",
)

result, elapse = engine("image.jpg")
```

This is useful for domain-specific OCR (e.g., mathematical notation, non-Latin scripts, handwritten text) where pre-trained models may underperform.

## Related Concepts

- [[PyMuPDF4LLM]] — the conversion tool that uses RapidOCR as its preferred OCR plugin
- [[ONNX Runtime]] — the inference engine that executes RapidOCR's ONNX models
- [[PyMuPDF Layout]] — the layout analysis module (does not use RapidOCR; uses GNN on PDF internals)
- [[PDF-to-Markdown Pipeline]] — the overall workflow
- [[Tesseract OCR]] — the other major OCR engine used in the pipeline
- [[Leptonica]] — image preprocessing library (used by Tesseract, not by RapidOCR)
- [[PDF Conversion Tools]] — comparative landscape; RapidOCR appears in Nougat and Marker as well
- [[Tokenization]] — OCR output text must be tokenized consistently for downstream NLP analysis
