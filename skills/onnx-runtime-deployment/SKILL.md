---
name: onnx-runtime-deployment
description: Export, integrate, and diagnose local ONNX inference with ONNX Runtime in C++ or Python. Use for model parity, image preprocessing, execution provider selection, latency, or packaging inference in desktop apps and services.
---

# ONNX Runtime deployment

Start from the exact model, exporter, ONNX opset, ONNX Runtime version, and target hardware. Reuse the existing model pipeline where possible. If the model has external data, track its sidecar files alongside the ONNX artifact.

## Preserve the inference contract

- Inspect session metadata for input and output names, tensor ranks, layout, dtype, and dynamic dimensions. Match the reference preprocessing, including color order, resizing and padding, interpolation, normalization, and batch ordering. In C++, check the strides and lifetime of the buffer behind the tensor, especially for sliced or non-contiguous images.
- Record the postprocessing contract, including label mapping, confidence thresholds, coordinate transforms, and suppression rules where applicable. When comparing Python and C++ or original and exported models, inspect transformed inputs and intermediate outputs before changing thresholds.
- First check parity on a small representative set using the reference pipeline and a CPU execution provider. Cover typical data and cases near decision boundaries. Use task-level acceptance criteria along with numeric tolerances for tensors.

## Choose and verify the runtime

- Check the intended execution provider and its runtime dependencies for the target OS and architecture. Inspect which provider handles the operators, since fallback can affect latency and memory. Confirm how unavailable providers are handled at startup.
- Reuse sessions. Measure warm and cold latency separately, and measure preprocessing and postprocessing alongside inference. When testing concurrency, record thread configuration, throughput, p95 latency, and memory on target hardware.
- Compare quantized or provider-optimized models to the baseline on the same task metrics. Package the selected runtime, model, external data, and preprocessing configuration. Smoke-test the actual installed app or deployed service with representative inputs when the environment is available.

## References

- [ONNX Runtime C++](https://onnxruntime.ai/docs/get-started/with-cpp.html)
- [Execution providers](https://onnxruntime.ai/docs/execution-providers/)
- [Thread management](https://onnxruntime.ai/docs/performance/tune-performance/threading.html)
- [ONNX Runtime quantization](https://onnxruntime.ai/docs/performance/model-optimizations/quantization.html)
