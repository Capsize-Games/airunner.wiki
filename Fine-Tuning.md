# Fine-Tuning Guide

**Last Updated:** October 26, 2025  
**Status:** Complete and Production-Ready

---

## 📋 Overview

AI Runner includes a comprehensive fine-tuning system that allows you to customize LLM models to match specific writing styles, conversational tones, domain vocabularies, or response formats. The system uses **LoRA (Low-Rank Adaptation)** via the PEFT library, enabling efficient training on consumer hardware.

### Key Features

- ✅ **5 Optimized Training Presets** - Pre-configured scenarios for common use cases
- ✅ **LoRA/PEFT Integration** - Memory-efficient adapter-based training
- ✅ **Drag & Drop UI** - Easy file selection and dataset management
- ✅ **Real-Time Progress** - Live progress bar and status messages
- ✅ **Cooperative Cancellation** - Stop training at any time
- ✅ **Database Persistence** - Automatic tracking of trained adapters
- ✅ **Custom Parameter Overrides** - Fine-grained control when needed

### Important Philosophy: Style, Not Facts

⚠️ **Critical Concept:** Fine-tuning is for teaching **STYLE**, not **FACTS**.

- ✅ **Use Fine-Tuning For:** Writing style, tone, vocabulary, response format, conversation patterns
- ❌ **Don't Use Fine-Tuning For:** New knowledge, facts, data, documentation

**For factual information**, use the RAG (Retrieval-Augmented Generation) system instead. See [Rag-Search.md](Rag-Search.md) for details.

---

## 🚀 Quick Start

### 1. Access the Fine-Tuning UI

1. Launch AI Runner: `airunner`
2. Navigate to the **Home** tab
3. Find the **Training Widget** (usually in the right column)

### 2. Prepare Training Data

Create text files containing examples of the style you want to teach:

```
examples/
├── author_style/
│   ├── chapter1.txt
│   ├── chapter2.txt
│   └── chapter3.txt
├── conversations/
│   ├── friendly_chat1.txt
│   └── friendly_chat2.txt
└── technical/
    ├── medical_terms.txt
    └── legal_vocabulary.txt
```

**File Format:** Plain text (.txt), Markdown (.md), or any format supported by document extraction.

### 3. Select Training Files

**Method 1: Drag & Drop**
- Drag files from your file manager directly onto the file list

**Method 2: Manual Selection**
- Click "Add Files" button
- Browse and select files

### 4. Choose a Training Scenario

Select from 5 optimized presets:

| Scenario | Use Case | Example |
|----------|----------|---------|
| **Author Style** | Mimic an author's writing style | Hemingway, Shakespeare, technical writing |
| **Conversational Tone** | Adjust chatbot personality | Friendly, professional, casual |
| **Domain Vocabulary** | Specialize in technical jargon | Medical, legal, programming |
| **Response Format** | Teach specific output formats | Markdown, JSON, bullet points |
| **Custom** | Full control over all parameters | Advanced users only |

### 5. Preview Training Examples

Click **Preview** to see how your files will be processed:
- Text chunking
- Paragraph preservation (for author style)
- Example count

This helps verify your data before starting training.

### 6. Start Training

1. Enter an **Adapter Name** (e.g., "hemingway_style", "medical_assistant")
2. Click **Start Training**
3. Monitor progress bar and status messages
4. Wait for completion (or cancel if needed)

### 7. Use Your Trained Adapter

After training:
- Adapter is saved to: `~/.airunner/text/models/llm/adapters/<model_name>/<adapter_name>/`
- Database record created automatically
- Load via LLM settings to use in conversations

---

## 📊 Training Scenarios Explained

### 1. Author Style 👨‍💻

**Purpose:** Teach the model to write like a specific author or in a specific writing style.

**Optimized For:**
- Preserving paragraph structure
- Learning stylistic patterns
- Capturing voice and tone

**LoRA Configuration:**
- Rank: 16 (higher for style nuances)
- Alpha: 32
- Dropout: 0.05
- Epochs: 3
- Target Modules: All attention layers

**Example Use Cases:**
- Mimic Ernest Hemingway's concise prose
- Match corporate writing style guidelines
- Replicate academic paper formatting

**Training Data Tips:**
- Use 5-10 representative samples
- Include varied sentence structures
- Aim for 2000-5000 words per file

---

### 2. Conversational Tone 💬

**Purpose:** Adjust the chatbot's personality and conversation style.

**Optimized For:**
- Dialogue patterns
- Response tone (friendly, formal, casual)
- Interaction flow

**LoRA Configuration:**
- Rank: 8
- Alpha: 16
- Dropout: 0.1
- Epochs: 2
- Learning Rate: 2e-4

**Example Use Cases:**
- Friendly customer service bot
- Professional business assistant
- Casual gaming companion

**Training Data Format:**
```
User: Hello! How are you?
Assistant: Hey there! I'm doing great, thanks for asking! 😊 How can I help you today?

User: What's the weather like?
Assistant: Let me check that for you! Just give me a sec...
```

**Training Data Tips:**
- Include both sides of conversations
- Use consistent tone throughout
- 10-20 conversation examples recommended

---

### 3. Domain Vocabulary 🏥⚖️💻

**Purpose:** Specialize the model in technical terminology and domain-specific language.

**Optimized For:**
- Technical jargon
- Specialized vocabulary
- Industry-specific phrasing

**LoRA Configuration:**
- Rank: 8
- Alpha: 16
- Dropout: 0.1
- Epochs: 4 (more repetition for vocabulary)
- Warmup Steps: 100

**Example Use Cases:**
- Medical terminology assistant
- Legal document helper
- Programming language tutor

**Training Data Format:**
```
Myocardial Infarction:
A myocardial infarction, commonly known as a heart attack, occurs when blood flow to a part of the heart is blocked for a long enough time that part of the heart muscle is damaged or dies.

Nephrology:
Nephrology is the medical specialty concerned with the kidneys, including their physiology, diseases, and treatment.
```

**Training Data Tips:**
- Define terms clearly
- Use terms in context
- Include variations and synonyms
- 50-100 term definitions recommended

---

### 4. Response Format 📝

**Purpose:** Train the model to output information in specific formats.

**Optimized For:**
- Structured output (JSON, Markdown, XML)
- Consistent formatting
- Template adherence

**LoRA Configuration:**
- Rank: 8
- Alpha: 16
- Dropout: 0.05
- Epochs: 3

**Example Use Cases:**
- Always respond in Markdown bullet points
- Output JSON objects
- Use specific template structures

**Training Data Format:**
```markdown
Query: What is Python?

Response:
# Python

**Category:** Programming Language
**Type:** Interpreted, High-level
**Key Features:**
- Easy to read syntax
- Dynamic typing
- Extensive standard library
```

**Training Data Tips:**
- Be extremely consistent with formatting
- Include many examples of the same format
- 20-30 formatted examples recommended

---

### 5. Custom ⚙️

**Purpose:** Advanced users who want full control over all training parameters.

**Available Parameters:**
- `num_train_epochs` - Number of training passes (default: 3)
- `learning_rate` - Step size for optimization (default: 5e-5)
- `per_device_train_batch_size` - Batch size (default: 4)
- `gradient_accumulation_steps` - Gradient accumulation (default: 4)
- `warmup_steps` - Learning rate warmup (default: 100)
- `gradient_checkpointing` - Memory optimization (default: True)
- `lora_r` - LoRA rank (default: 8)
- `lora_alpha` - LoRA scaling (default: 16)
- `lora_dropout` - LoRA dropout (default: 0.1)

**When to Use Custom:**
- You understand LoRA hyperparameters
- Presets don't fit your use case
- You're experimenting with training techniques

---

## 🛠️ Advanced Usage

### Custom Parameter Overrides

Even when using a preset, you can override specific parameters:

```python
# Via API
from airunner.components.llm.training_presets import TrainingScenario

training_data = {
    "files": ["style1.txt", "style2.txt"],
    "adapter_name": "custom_author",
    "preset": TrainingScenario.AUTHOR_STYLE.value,
    
    # Override preset defaults
    "num_train_epochs": 5,  # More epochs
    "learning_rate": 1e-5,  # Lower learning rate
}

self.emit_signal(SignalCode.LLM_START_FINE_TUNE, training_data)
```

### Adapter Management

**List Adapters:**
```bash
ls ~/.airunner/text/models/llm/adapters/<model_name>/
```

**Load Adapter in Code:**
```python
from airunner.components.llm.managers.llm_model_manager import LLMModelManager

manager = LLMModelManager()
manager.load_adapter("hemingway_style")
```

**Database Records:**
```python
from airunner.components.llm.data.fine_tuned_model import FineTunedModel

# Query all fine-tuned models
models = FineTunedModel.objects.all()

for model in models:
    print(f"Name: {model.name}")
    print(f"Adapter Path: {model.adapter_path}")
    print(f"Created: {model.created_at}")
```

### Progress Monitoring via Signals

```python
def on_fine_tune_progress(self, data: Dict):
    """Handle training progress updates."""
    progress = data.get("progress", 0)
    step = data.get("step", 0)
    message = data.get("message", "")
    
    print(f"Progress: {progress}% (Step {step})")
    print(f"Status: {message}")

# Register handler
self.register(SignalCode.LLM_FINE_TUNE_PROGRESS, self.on_fine_tune_progress)
```

---

## 🧪 Testing Your Fine-Tuned Model

### 1. Visual Comparison

Before training:
```
Prompt: "Describe a sunset"
Response: "The sun sets below the horizon, creating beautiful colors in the sky."
```

After training (Hemingway style):
```
Prompt: "Describe a sunset"
Response: "The sun went down. The sky turned red. It was good."
```

### 2. Automated Testing

Run the comprehensive test suite:
```bash
pytest tests/components/llm/test_fine_tuning_flow.py -v
```

### 3. A/B Comparison

1. Generate response without adapter
2. Load adapter
3. Generate same prompt with adapter
4. Compare outputs

---

## 📈 Best Practices

### ✅ DO

- **Use consistent, high-quality training data**
- **Preview your examples before training**
- **Start with presets, then customize if needed**
- **Train on STYLE, not FACTS**
- **Use meaningful adapter names** (e.g., "medical_terms_v2", not "adapter1")
- **Keep training data focused** (one style/tone per adapter)
- **Monitor training progress** (cancel if loss doesn't decrease)

### ❌ DON'T

- **Don't mix different styles in one adapter**
- **Don't use random, low-quality text**
- **Don't try to teach facts** (use RAG instead)
- **Don't over-train** (more epochs ≠ better)
- **Don't ignore preview warnings** (low example count, etc.)
- **Don't train without GPU** (CPU training is impractically slow)

---

## 🔧 Troubleshooting

### Training Fails Immediately

**Symptom:** Error message right after clicking "Start Training"

**Common Causes:**
- No training files selected
- Model not loaded
- Insufficient VRAM

**Solution:**
```bash
# Check VRAM usage
nvidia-smi

# Ensure model is loaded in LLM settings
# Consider using a smaller model (e.g., 7B instead of 13B)
```

### Training Progresses but Never Completes

**Symptom:** Progress bar stuck at 90-95%

**Cause:** Large dataset or slow hardware

**Solution:**
- Be patient (training can take 10-30 minutes on large datasets)
- Check system resources (ensure not swapping to disk)
- Consider reducing `num_train_epochs` or dataset size

### Adapter Doesn't Change Model Behavior

**Symptom:** Model outputs same responses with/without adapter

**Common Causes:**
- Insufficient training epochs
- Training data too small
- Training data not representative of desired style

**Solution:**
- Increase `num_train_epochs` to 5-10
- Add more training examples (aim for 20+ files)
- Verify training data matches desired output style

### Out of Memory (OOM) Errors

**Symptom:** `RuntimeError: CUDA out of memory`

**Solutions:**
1. **Reduce batch size:**
   ```python
   training_data["per_device_train_batch_size"] = 1
   training_data["gradient_accumulation_steps"] = 8
   ```

2. **Enable gradient checkpointing:**
   ```python
   training_data["gradient_checkpointing"] = True
   ```

3. **Use smaller LoRA rank:**
   ```python
   training_data["lora_r"] = 4  # Lower than default 8
   ```

4. **Close other applications** using VRAM

---

## 🔗 Related Documentation

- [Rag-Search.md](Rag-Search.md) - For teaching facts and knowledge
- [AI-Runner-Manual.md](AI-Runner-Manual.md) - General usage guide
- [Development.md](Development.md) - Contributing to fine-tuning system
- [Modules.md](Modules.md) - LLM module architecture

---

## 📚 Technical Details

### Architecture

The fine-tuning system consists of:

1. **TrainingMixin** (`src/airunner/components/llm/managers/training_mixin.py`)
   - 606 lines of LoRA/PEFT training logic
   - Inherits into `LLMModelManager`
   - Handles dataset building, training orchestration, progress callbacks

2. **TrainingWidget** (`src/airunner/components/home_stage/gui/widgets/training_widget.py`)
   - 1114 lines of UI implementation
   - File selection, preview, progress monitoring
   - Placed on home tab in 2-column layout

3. **TrainingPresets** (`src/airunner/components/llm/training_presets.py`)
   - 154 lines defining 5 scenario configurations
   - `TrainingScenario` enum and `TrainingPreset` dataclass

4. **Worker Integration** (`src/airunner/components/llm/workers/llm_generate_worker.py`)
   - Background thread execution
   - Signal-based communication
   - Progress callbacks and cancellation handling

### Signal Flow

```
User Clicks "Start Training"
         ↓
TrainingWidget.on_start_button_clicked()
         ↓
emit LLM_START_FINE_TUNE signal
         ↓
llm_generate_worker.on_llm_start_fine_tune_signal()
         ↓
Spawn training thread → _run_fine_tune()
         ↓
model_manager.train() (TrainingMixin)
         ↓
Progress callbacks → emit LLM_FINE_TUNE_PROGRESS
         ↓
TrainingWidget updates progress bar
         ↓
Training completes → FineTunedModel.create_record()
         ↓
emit LLM_FINE_TUNE_COMPLETE
         ↓
TrainingWidget shows completion message
```

### Database Schema

```sql
CREATE TABLE fine_tuned_models (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    name TEXT NOT NULL,
    adapter_path TEXT,
    files TEXT,  -- JSON array of training file paths
    settings TEXT,  -- JSON object of training parameters
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

### Testing

Comprehensive test suite with 31 tests covering:
- Training preset configurations
- Validation prerequisites
- Worker orchestration flow
- Progress callbacks
- Dataset preparation (chunking, paragraph preservation)
- Adapter path management
- Cancellation mechanism
- Parameter overrides
- Database persistence
- Integration scenarios (all 5 presets)

**Run Tests:**
```bash
pytest tests/components/llm/test_fine_tuning_flow.py -v
```

---

## 🤝 Contributing

See [Development.md](Development.md) for:
- Setting up development environment
- Code style guidelines
- Submitting pull requests

**Fine-Tuning System Maintainer:** AI Runner Core Team

---

**Questions or Issues?** Open an issue on [GitHub](https://github.com/Capsize-Games/airunner) or join our community chat.
