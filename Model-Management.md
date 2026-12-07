# Model Management System

The model management package (`services/src/airunner_services/model_management/`) provides hardware detection, quantization selection, a model metadata registry, and VRAM/RAM tracking for the headless service. Torch-dependent exports are loaded lazily via `__getattr__` so API and catalog code can import the package without requiring PyTorch.

## Components

| Component | Description |
|---|---|
| `HardwareProfiler` / `HardwareProfile` | Probes VRAM, RAM, CPU count, driver version, and CUDA compute capability via PyTorch and `nvidia-smi` |
| `QuantizationStrategy` | Selects a quantization level for a model size and hardware profile |
| `ModelRegistry` | Stores metadata and aliases for LLM, text-to-image, text-to-speech, and speech-to-text models |
| `MemoryAllocator` | Tracks VRAM and RAM allocations against a hardware profile |
| `ModelResourceManager` | Coordinates unload/offload, memory-pressure checks, and external VRAM queries (`nvidia-smi` / `rocm-smi`) |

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

| Type (`ModelType`) | Description |
|---|---|
| `LLM` | Large language models |
| `TEXT_TO_IMAGE` | Image generation models |
| `TEXT_TO_SPEECH` | Text-to-speech models |
| `SPEECH_TO_TEXT` | Speech-to-text models |

## Quantization Levels

| Level (`QuantizationLevel`) | Value | Description |
|---|---|---|
| `NONE` | `none` | Full precision (FP32) |
| `FLOAT16` | `fp16` | Half precision (FP16) |
| `BFLOAT16` | `bf16` | Brain float 16 (BF16) |
| `INT8` | `8bit` | 8-bit quantization |
| `INT4` | `4bit` | 4-bit quantization |
| `INT2` | `2bit` | 2-bit quantization |

## Model Providers

`ModelProvider` enum values defined in `model_registry.py`:

- `MISTRAL` (`mistral`)
- `OPENAI` (`openai`)
- `QWEN` (`qwen`)
- `LLAMA` (`llama`)
- `STABLE_DIFFUSION` (`stable_diffusion`)
- `HUNYUAN` (`hunyuan`)
- `WHISPER` (`whisper`)
- `BARK` (`bark`)

## See Also

- [Architecture](Architecture.md) - System architecture
- [Settings](Settings.md) - Configuration options
- [Installation](Installation-instructions.md) - Setup and dependency notes
