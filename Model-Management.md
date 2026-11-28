# Model Management System

The model management system provides centralized hardware detection, quantization selection, model registry, and memory tracking for the AI Runner service. It is part of the headless daemon; there is no desktop GUI.

## Overview

The system handles:

- **Hardware Profiling** - Detect VRAM, RAM, and compute capability
- **Quantization Strategy** - Select quantization based on hardware
- **Model Registry** - Metadata for supported models with hardware requirements
- **Memory Allocation** - Track VRAM/RAM allocation across loaded models

## Architecture

### Components

| Component | Description |
|-----------|-------------|
| `HardwareProfiler` / `HardwareProfile` | Detects system resources (VRAM, RAM, compute capability) via torch, `nvidia-smi`, and `rocm-smi` |
| `QuantizationStrategy` | Selects quantization for a model size and hardware profile |
| `ModelRegistry` | Metadata for LLM, text-to-image, text-to-speech, and speech-to-text models |
| `MemoryAllocator` | Tracks VRAM/RAM allocation for a hardware profile |
| `ModelResourceManager` | Coordinates service-model unload/offload and memory checks |

Source: `services/src/airunner_services/model_management/`. Torch-dependent pieces are imported lazily so the API can run without a torch installation.

## Usage

### Hardware Detection

```python
from airunner_services.model_management import HardwareProfiler

profiler = HardwareProfiler()
profile = profiler.get_profile()
print(f"VRAM: {profile.total_vram_gb} / {profile.available_vram_gb} GB")
print(f"RAM: {profile.total_ram_gb} / {profile.available_ram_gb} GB")
print(f"CUDA Compute: {profile.cuda_compute_capability}")
```

### Quantization Selection

```python
from airunner_services.model_management import (
    HardwareProfiler,
    QuantizationStrategy,
)

strategy = QuantizationStrategy()
config = strategy.select_quantization(
    model_size_gb=14.0,
    hardware=HardwareProfiler().get_profile(),
)
print(config.level, config.estimated_memory_gb)
```

### Model Registry

```python
from airunner_services.model_management import ModelRegistry

registry = ModelRegistry()
print(registry.get_model("Qwen/Qwen3.5-9B"))
print(registry.list_models())
```

### Memory Management

```python
from airunner_services.model_management import ModelResourceManager

manager = ModelResourceManager()
print(manager.check_memory_pressure())
```

## Model Types

| Type | Description |
|------|-------------|
| `LLM` | Large Language Models |
| `TEXT_TO_IMAGE` | Image generation models |
| `TEXT_TO_SPEECH` | Text-to-speech models |
| `SPEECH_TO_TEXT` | Speech-to-text models |

## Quantization Levels

| Level | Description |
|-------|-------------|
| `NONE` | Full precision (FP32) |
| `FLOAT16` | Half precision (FP16) |
| `BFLOAT16` | Brain float 16 (BF16) |
| `INT8` | 8-bit quantization |
| `INT4` | 4-bit quantization |
| `INT2` | 2-bit quantization |

## Model Providers

Supported model providers:

- **Mistral** - Mistral AI models
- **OpenAI** - OpenAI models (including Whisper)
- **Qwen** - Qwen models
- **Llama** - Llama models
- **StableDiffusion** - Stable Diffusion models
- **Hunyuan** - Hunyuan models
- **Whisper** - Whisper models
- **Bark** - Bark text-to-speech models

## See Also

- [Architecture](Architecture.md) - System architecture
- [Settings](Settings.md) - Configuration options
- [Installation](Installation-instructions.md) - Hardware requirements
