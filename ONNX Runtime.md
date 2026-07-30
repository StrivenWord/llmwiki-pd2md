---
title: ONNX Runtime
created: "2026-07-27T19:00:00.000Z"
modified: "2026-07-27T19:00:00.000Z"
tags:
  - onnx-runtime
  - hardware
  - ocr
  - pdf-conversion
  - tools
  - dsa-document-management
---

ONNX Runtime is Microsoft's cross-platform, high-performance inference engine for [Open Neural Network Exchange (ONNX)](https://onnx.ai/) models. It provides a unified API for executing trained ML models across diverse hardware — from CPUs to GPUs to specialized NPUs — through its **Execution Provider (EP)** framework.

- **Website**: [onnxruntime.ai](https://onnxruntime.ai/)
- **Installation Guide**: [onnxruntime.ai/docs/install](https://onnxruntime.ai/docs/install/)
- **Execution Providers**: [onnxruntime.ai/docs/execution-providers](https://onnxruntime.ai/docs/execution-providers/)
- **GitHub**: [microsoft/onnxruntime](https://github.com/microsoft/onnxruntime)
- **License**: MIT
- **Current version**: 1.28.0 (Python ≥3.11 for latest)

## Why It Appears in the PDF Pipeline

ONNX Runtime enters the [[PDF-to-Markdown Pipeline]] through [[RapidOCR]], which converts PaddleOCR's text detection and recognition models into ONNX format and executes them via ONNX Runtime. This allows OCR to run on any hardware that ONNX Runtime supports, without a hard dependency on the full PaddlePaddle framework.

The [[PyMuPDF Layout]] module does **not** use ONNX Runtime — its GNN inference runs on structured PDF data through its own C++ runtime. ONNX Runtime is exclusively relevant to the OCR path.

## Architecture: Execution Providers

ONNX Runtime uses an extensible **Execution Provider** framework to delegate model subgraphs to hardware-specific acceleration libraries. The `GetCapability()` interface allocates nodes to the appropriate EP based on operator support and hardware availability.

```python
import onnxruntime as ort

# Query available providers
providers = ort.get_available_providers()
print(providers)
# e.g., ['CUDAExecutionProvider', 'CPUExecutionProvider']

# Set provider priority (highest priority first)
sess = ort.InferenceSession(
    "model.onnx",
    providers=['CUDAExecutionProvider', 'CPUExecutionProvider']
)
```

The provider list is ordered by priority. If the highest-priority provider cannot execute a node, it falls back to the next one. `CPUExecutionProvider` is always available as the ultimate fallback.

## Hardware Compatibility Matrix

### CPU (default)

- **Package**: `pip install onnxruntime`
- **Platforms**: All (Windows, Linux, macOS, ARM)
- **Requirements**: None beyond the package itself
- **Notes**: Always available; sufficient for most OCR workloads. OCR with dynamic image shapes (variable text regions) may not benefit significantly from GPU acceleration.

### NVIDIA CUDA

- **Package**: `pip install onnxruntime-gpu`
- **CUDA versions**: 12.x (default since v1.19), 13.x (default since v1.27), 11.x (legacy)
- **cuDNN**: 9.x required for CUDA 12.x/13.x builds; 8.x for older builds
- **Compatibility**: CUDA minor version compatibility applies — a build with CUDA 12.8 works with any CUDA 12.x driver
- **PyTorch integration**: `onnxruntime.preload_dlls(cuda=True, cudnn=True)` can load CUDA/cuDNN DLLs from PyTorch's site-packages, avoiding manual CUDA toolkit installation
- **Install with bundled CUDA/cuDNN**: `pip install onnxruntime-gpu[cuda,cudnn]`

```python
import onnxruntime as ort

sess = ort.InferenceSession("model.onnx", providers=[
    ('CUDAExecutionProvider', {
        'device_id': 0,
        'gpu_mem_limit': 2 * 1024 * 1024 * 1024,  # 2 GB
        'cudnn_conv_algo_search': 'EXHAUSTIVE',
        'arena_extend_strategy': 'kNextPowerOfTwo',
        'do_copy_in_default_stream': True,
    }),
    'CPUExecutionProvider',
])
```

### NVIDIA TensorRT

- **Package**: `pip install onnxruntime-gpu` (TensorRT EP included)
- **Requirements**: TensorRT installed and compatible with the ONNX model
- **Notes**: Highest performance for NVIDIA GPUs when models are compatible; requires TensorRT engine building step

### DirectML (Windows)

- **Package**: `pip install onnxruntime-directml`
- **Requirements**: Windows 10 Build 18362+, DirectX 12 capable GPU
- **Compatible hardware**: NVIDIA Kepler (GTX 600+) / AMD GCN (HD 7000+) / Intel Haswell (4th-gen) iGPU / Qualcomm Adreno 600+
- **Status**: Sustained engineering mode — new Windows projects should use **WinML** instead
- **Notes**: Does not support parallel execution or memory pattern optimizations; `execution_mode` must be `ORT_SEQUENTIAL` and `enable_mem_pattern` must be `False`

### CoreML (Apple)

- **Package**: Built into `onnxruntime` for macOS
- **Requirements**: macOS 10.15+ (iOS 13+); Apple Neural Engine recommended
- **Core ML versions**: NeuralNetwork format (Core ML 3+, iOS 13+/macOS 10.15+); MLProgram format (Core ML 5+, iOS 15+/macOS 12+)
- **Device options**: `CPUOnly`, `CPUAndNeuralEngine`, `CPUAndGPU`, `ALL`
- **Notes**: For iOS, pre-built binaries available via CocoaPods

### Intel OpenVINO

- **Package**: `pip install onnxruntime-openvino` (Intel-managed)
- **Requirements**: Intel CPU/GPU/VPU with OpenVINO toolkit
- **Notes**: Optimized for Intel hardware; good for edge deployment

### Huawei CANN

- **Package**: Built into `onnxruntime-gpu` for Ascend platforms
- **Requirements**: Huawei Ascend NPU with CANN software stack
- **Status**: Preview

### Other Providers

| Provider | Hardware | Status |
|---|---|---|
| AMD ROCm | AMD GPUs | Deprecated |
| AMD MIGraphX | AMD GPUs | Available |
| Qualcomm QNN | Qualcomm SoCs | Available |
| Android NNAPI | Android devices | Available |
| XNNPACK | ARM/x86 (edge) | Available |
| WebGPU | Web browsers | Available |
| Arm Compute Library | ARM SoCs | Preview |
| Arm NN | ARM SoCs | Preview |
| Xilinx Vitis-AI | Xilinx FPGAs | Preview |
| Azure | Cloud | Preview |

## Session Options

Key configuration parameters for optimizing inference:

| Option | Purpose |
|---|---|
| `graph_optimization_level` | `ORT_ENABLE_ALL` applies constant folding, operator fusion, etc. |
| `intra_op_num_threads` | Threads for parallelizing a single operator (default: auto-detect) |
| `inter_op_num_threads` | Threads for parallelizing independent operators (default: auto-detect) |
| `enable_cpu_mem_arena` | Memory pooling to reduce allocation overhead |
| `execution_mode` | `ORT_SEQUENTIAL` or `ORT_PARALLEL` |
| `log_severity_level` | 4 = ERROR only (suppress verbose logging) |

Thread counts are validated against `os.cpu_count()`; values outside 1 to CPU count are rejected. Use `-1` to let ONNX Runtime auto-determine.

## Practical Relevance to the DSA Pipeline

For the [[PDF-to-Markdown Pipeline]]:

1. **CPU is the default and sufficient** for most academic paper conversion. RapidOCR's text detection and recognition models run efficiently on CPU for typical document sizes.
2. **GPU acceleration via CUDA** becomes relevant for batch processing hundreds of scanned documents or when using high-resolution OCR (`ocr_dpi=300+`).
3. **Dynamic image shapes**: OCR workloads often process images of varying dimensions (different page sizes, zoom levels). GPU acceleration benefits are less predictable with dynamic shapes compared to fixed-size inference.
4. **RapidOCR's provider priority**: When installed, RapidOCR auto-detects available providers with priority: CANN → DirectML → CUDA → CPU. No manual configuration needed.
5. **No GPU needed for layout analysis**: [[PyMuPDF Layout]] operates on structured PDF data, not pixel arrays, and runs entirely on CPU.

## Related Concepts

- [[RapidOCR]] — the OCR engine that uses ONNX Runtime in this pipeline
- [[PyMuPDF4LLM]] — the conversion tool that invokes RapidOCR via ONNX Runtime
- [[PDF-to-Markdown Pipeline]] — the overall workflow
- [[Transformer]] — ONNX format can export transformer models for deployment via ONNX Runtime
- [[Inference]] — ONNX Runtime is an inference engine, not a training framework
