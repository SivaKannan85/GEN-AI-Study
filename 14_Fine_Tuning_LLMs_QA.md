# Fine-Tuning Large Language Models: 100 Essential Q&A

## Overview
This comprehensive guide provides 100 questions and answers specifically focused on fine-tuning Large Language Models (LLMs). Whether you're adapting a pre-trained model for a specific domain, implementing parameter-efficient methods like LoRA, or setting up RLHF pipelines, this guide covers all aspects of LLM fine-tuning.

For comprehensive coverage including pre-training from scratch, see the full "Training Large Language Models" guide.

---

## Section 1: Fine-Tuning Fundamentals (Q1-Q5)

### Q1: What is the difference between pre-training and fine-tuning?
**A:**
- **Pre-training**: Trains the model from scratch on vast amounts of general text data (books, websites, articles) to learn basic language understanding. This is expensive and time-consuming.
- **Fine-tuning**: Takes a pre-trained model and trains it further on specific, often smaller datasets to specialize it for particular tasks (e.g., medical Q&A, code generation, customer support).

### Q2: What is the difference between base models and chat models?
**A:**
- **Base models**: Pre-trained on raw text, complete prompts, not conversational
  - Example: GPT-3, LLaMA-2-base
  - Use: Further fine-tuning, completion tasks
- **Chat models**: Fine-tuned for instruction-following and dialogue
  - Example: ChatGPT, LLaMA-2-chat, Claude
  - Use: Conversational AI, assistants, Q&A
  - Training: Additional fine-tuning with instruction data + RLHF

### Q3: What is the difference between training from scratch and fine-tuning?
**A:**
- **Training from scratch**:
  - Start with random weights
  - Requires massive data (100GB-TB of text)
  - Extremely expensive (millions of dollars for large models)
  - Necessary for base models or unique architectures
- **Fine-tuning**:
  - Start from pre-trained model
  - Requires smaller datasets (MB-GB)
  - Much cheaper (hundreds to thousands of dollars)
  - Recommended for most use cases

### Q4: What batch size should you use?
**A:** Batch size considerations:
- **Small batches (8-32)**: More updates, noisier gradients, better generalization
- **Large batches (256-2048)**: Faster training, more stable, may need higher LR
- **Practical limits**: GPU memory constraints
- **Modern LLMs**: Often use very large batches (1M+ tokens)
- **Rule of thumb**: Use largest batch that fits in memory, adjust LR proportionally
- **Gradient accumulation**: Simulate larger batches

### Q5: What is prompt engineering vs. fine-tuning for deployment?
**A:**
- **Prompt engineering**:
  - No training required
  - Fast iteration
  - Lower cost
  - Less predictable
  - Best for: Quick prototypes, flexible tasks
- **Fine-tuning**:
  - Requires training data and compute
  - More reliable, consistent
  - Better performance on specific tasks
  - Higher upfront cost
  - Best for: Production systems, specialized domains
**Strategy**: Start with prompting, fine-tune if needed

---

## Section 2: Fine-Tuning Methods & Techniques (Q6-Q20)

### Q6: What is instruction fine-tuning?
**A:** Instruction fine-tuning trains models to follow instructions:
- **Data format**: (instruction, input, output) triplets
- **Purpose**: Make models helpful, controllable assistants
- **Datasets**: FLAN, Alpaca, Dolly, ShareGPT
- **Method**: Supervised fine-tuning on instruction-completion pairs
- **Result**: Models that understand and follow user requests
- **Example**: "Translate to French: Hello" → "Bonjour"

### Q7: What is RLHF (Reinforcement Learning from Human Feedback)?
**A:** RLHF aligns models with human preferences:
**Steps**:
1. **Supervised fine-tuning**: Train on high-quality demonstrations
2. **Reward model training**: Train a model to score outputs based on human preferences
3. **RL optimization**: Use PPO to optimize against reward model
**Benefits**: Better alignment, safety, helpfulness
**Challenges**: Complex, requires human annotation
**Used in**: ChatGPT, Claude, GPT-4

### Q8: What is LoRA (Low-Rank Adaptation)?
**A:** LoRA is an efficient fine-tuning method:
- **Method**: Add small trainable matrices to frozen model weights
- **Math**: W_new = W_frozen + A×B (where A, B are low-rank)
- **Parameters**: Train only 0.1-1% of original parameters
- **Benefits**: Much faster, less memory, multiple adapters possible
- **Use case**: Fine-tune large models on consumer GPUs
- **Trade-off**: Slightly lower quality than full fine-tuning
```python
from peft import LoraConfig, get_peft_model
config = LoraConfig(r=8, lora_alpha=32, target_modules=["q_proj", "v_proj"])
model = get_peft_model(model, config)
```

### Q9: What is QLoRA?
**A:** QLoRA combines quantization with LoRA for efficient fine-tuning:
- **Innovation**: Load base model in 4-bit precision
- **LoRA adapters**: Train in higher precision
- **Memory**: Fine-tune 65B models on single 48GB GPU
- **Quality**: Matches full fine-tuning performance
- **Use case**: Resource-constrained fine-tuning
- **Breakthrough**: Democratizes LLM fine-tuning

### Q10: What is the difference between full fine-tuning and parameter-efficient fine-tuning (PEFT)?
**A:**
- **Full fine-tuning**:
  - Update all model parameters
  - Requires full model in memory
  - Best quality but expensive
  - Need powerful GPUs
- **PEFT (LoRA, Adapters, Prefix Tuning)**:
  - Update only small subset of parameters
  - Much lower memory and compute
  - Faster training
  - Slightly lower quality
  - Enables fine-tuning on consumer hardware

### Q11: What are adapter layers?
**A:** Adapters are small modules inserted into frozen pre-trained models:
- **Structure**: Small feed-forward networks inserted between layers
- **Training**: Only adapter parameters are updated
- **Parameters**: Add 0.5-5% additional parameters
- **Benefits**: Multiple task-specific adapters for one base model
- **Trade-off**: Slight increase in inference time
- **Variants**: Bottleneck adapters, parallel adapters

### Q12: What is prompt tuning?
**A:** Prompt tuning learns continuous prompt embeddings:
- **Method**: Prepend learnable vectors to input embeddings
- **Frozen**: Base model weights remain unchanged
- **Parameters**: Only prompt embeddings are trained (very few)
- **Length**: Typically 20-100 virtual tokens
- **Benefits**: Extremely parameter-efficient
- **Limitation**: Performance below fine-tuning for smaller models
- **Best for**: Very large models (10B+ parameters)

### Q13: What is prefix tuning?
**A:** Prefix tuning adds learnable parameters to each transformer layer:
- **Method**: Prepend trainable vectors to keys and values in each attention layer
- **Difference from prompt tuning**: Applied at every layer, not just input
- **Parameters**: More than prompt tuning, less than full fine-tuning
- **Performance**: Better than prompt tuning, competitive with full fine-tuning
- **Use case**: Balance between efficiency and performance

### Q14: How do you prepare data for fine-tuning?
**A:** Fine-tuning data preparation:
1. **Format data**: Match target task format (instructions, Q&A, completion)
2. **Quality over quantity**: 1,000 high-quality examples > 10,000 low-quality
3. **Diversity**: Cover various scenarios and edge cases
4. **Balance**: Ensure balanced representation of categories
5. **Validation split**: 10-20% for monitoring
6. **Formatting**: Use model's expected template (e.g., ChatML, Alpaca format)
7. **Length**: Ensure examples fit within context window

### Q15: What is catastrophic forgetting?
**A:** Catastrophic forgetting occurs when fine-tuning erases pre-trained knowledge:
- **Problem**: Model forgets general capabilities while learning specific task
- **Example**: Fine-tune on medical data → loses coding ability
- **Solutions**:
  - Mix general data with fine-tuning data
  - Use regularization (EWC, weight decay)
  - Lower learning rate for fine-tuning
  - Use PEFT methods (LoRA) that preserve base model
  - Continual learning techniques

### Q16: What learning rate should you use for fine-tuning?
**A:** Fine-tuning learning rates:
- **General rule**: 10-100x lower than pre-training
- **Typical range**: 1e-6 to 1e-4 (vs 1e-4 to 1e-3 for pre-training)
- **Full fine-tuning**: 1e-5 to 5e-5
- **LoRA/PEFT**: 1e-4 to 3e-4 (can be higher)
- **Why lower**: Preserve pre-trained knowledge
- **Tuning**: Experiment and monitor validation loss

### Q17: How many epochs should you fine-tune for?
**A:** Epoch recommendations:
- **Small datasets (<10k examples)**: 3-10 epochs
- **Medium datasets (10k-100k)**: 1-3 epochs
- **Large datasets (>100k)**: 1 epoch or less
- **Warning**: Over-fitting risk increases with epochs
- **Best practice**: Use early stopping based on validation loss
- **Monitor**: Training vs validation loss divergence

### Q18: What is multi-task fine-tuning?
**A:** Multi-task fine-tuning trains on multiple tasks simultaneously:
- **Method**: Mix datasets from different tasks in training
- **Format**: Each example labeled with task type
- **Benefits**: Improved generalization, task transfer, efficiency
- **Challenges**: Task balancing, potential interference
- **Examples**: T5, FLAN models
- **Sampling**: Balance examples across tasks (equal or weighted)

### Q19: How do you fine-tune for specific domains?
**A:** Domain-specific fine-tuning steps:
1. **Collect domain data**: Medical papers, legal documents, code, etc.
2. **Continued pre-training**: Optional step on domain text
3. **Create instruction dataset**: Domain-specific task examples
4. **Fine-tune**: Use appropriate method (full or PEFT)
5. **Evaluate**: Domain-specific benchmarks
6. **Iterate**: Improve data quality and coverage
**Example domains**: Medical (BioBERT), Legal (LegalBERT), Code (CodeLLaMA)

### Q20: What is DPO (Direct Preference Optimization)?
**A:** DPO is a simpler alternative to RLHF:
- **Method**: Directly optimize model on preference pairs without reward model
- **Data**: Pairs of (chosen, rejected) responses
- **Benefits**: Simpler than RLHF, no RL training needed, more stable
- **Performance**: Comparable to RLHF
- **Training**: Uses a classification-like loss on preference pairs
- **Popularity**: Increasingly used instead of PPO-based RLHF

---

## Section 3: Practical Implementation & Tools (Q21-Q43)

### Q21: How do I fine-tune LLaMA 2 with my own data?
**A:** Complete fine-tuning pipeline:
```python
from transformers import (
    AutoTokenizer,
    AutoModelForCausalLM,
    TrainingArguments,
    Trainer
)
from datasets import load_dataset
import torch

# 1. Load model and tokenizer
model_name = "meta-llama/Llama-2-7b-hf"
tokenizer = AutoTokenizer.from_pretrained(model_name)
tokenizer.pad_token = tokenizer.eos_token
model = AutoModelForCausalLM.from_pretrained(
    model_name,
    torch_dtype=torch.bfloat16,
    device_map="auto"
)

# 2. Prepare dataset
dataset = load_dataset("json", data_files="your_data.jsonl")

def format_instruction(example):
    text = f"### Instruction: {example['instruction']}\n### Response: {example['response']}"
    return {"text": text}

dataset = dataset.map(format_instruction)

def tokenize(element):
    return tokenizer(
        element["text"],
        truncation=True,
        max_length=512,
        padding="max_length"
    )

tokenized_dataset = dataset.map(
    tokenize,
    remove_columns=dataset["train"].column_names
)

# 3. Training configuration
training_args = TrainingArguments(
    output_dir="./llama2-finetuned",
    num_train_epochs=3,
    per_device_train_batch_size=4,
    gradient_accumulation_steps=4,
    learning_rate=2e-5,
    fp16=True,
    save_steps=100,
    logging_steps=10,
    warmup_steps=100,
)

# 4. Train
trainer = Trainer(
    model=model,
    args=training_args,
    train_dataset=tokenized_dataset["train"],
)

trainer.train()
trainer.save_model("./llama2-finetuned-final")
```

### Q22: How do I use LoRA to fine-tune open-source LLMs efficiently?
**A:** LoRA fine-tuning with PEFT library:
```python
from transformers import AutoTokenizer, AutoModelForCausalLM, TrainingArguments, Trainer
from peft import LoraConfig, get_peft_model, prepare_model_for_kbit_training
from datasets import load_dataset
import torch

# 1. Load model in 8-bit
model_name = "mistralai/Mistral-7B-v0.1"
model = AutoModelForCausalLM.from_pretrained(
    model_name,
    load_in_8bit=True,
    device_map="auto",
    torch_dtype=torch.float16
)
tokenizer = AutoTokenizer.from_pretrained(model_name)
tokenizer.pad_token = tokenizer.eos_token

# 2. Prepare model for training
model = prepare_model_for_kbit_training(model)

# 3. Configure LoRA
lora_config = LoraConfig(
    r=16,  # Rank
    lora_alpha=32,  # Scaling factor
    target_modules=["q_proj", "k_proj", "v_proj", "o_proj"],
    lora_dropout=0.05,
    bias="none",
    task_type="CAUSAL_LM"
)

model = get_peft_model(model, lora_config)
model.print_trainable_parameters()  # Shows only ~0.5% are trainable

# 4. Load and prepare dataset
dataset = load_dataset("your_dataset")

def tokenize_function(examples):
    return tokenizer(examples["text"], truncation=True, max_length=512)

tokenized_dataset = dataset.map(tokenize_function, batched=True)

# 5. Training arguments
training_args = TrainingArguments(
    output_dir="./mistral-lora",
    per_device_train_batch_size=8,
    gradient_accumulation_steps=2,
    num_train_epochs=3,
    learning_rate=3e-4,  # Higher LR for LoRA
    fp16=True,
    logging_steps=10,
    save_strategy="epoch"
)

# 6. Train
trainer = Trainer(
    model=model,
    args=training_args,
    train_dataset=tokenized_dataset["train"],
)

trainer.train()
model.save_pretrained("./mistral-lora-final")
```

### Q23: How do I use QLoRA to fine-tune 70B models on consumer hardware?
**A:** QLoRA enables fine-tuning large models on single GPU:
```python
from transformers import (
    AutoTokenizer,
    AutoModelForCausalLM,
    BitsAndBytesConfig,
    TrainingArguments
)
from peft import LoraConfig, prepare_model_for_kbit_training, get_peft_model
from trl import SFTTrainer
import torch

# 1. Quantization config (4-bit)
bnb_config = BitsAndBytesConfig(
    load_in_4bit=True,
    bnb_4bit_quant_type="nf4",  # Normal Float 4
    bnb_4bit_compute_dtype=torch.bfloat16,
    bnb_4bit_use_double_quant=True,  # Nested quantization
)

# 2. Load model in 4-bit
model_name = "meta-llama/Llama-2-70b-hf"
model = AutoModelForCausalLM.from_pretrained(
    model_name,
    quantization_config=bnb_config,
    device_map="auto",
    trust_remote_code=True
)
tokenizer = AutoTokenizer.from_pretrained(model_name)
tokenizer.pad_token = tokenizer.eos_token

# 3. Prepare for training
model = prepare_model_for_kbit_training(model)

# 4. LoRA config
lora_config = LoraConfig(
    r=64,
    lora_alpha=16,
    target_modules=["q_proj", "k_proj", "v_proj", "o_proj", "gate_proj", "up_proj", "down_proj"],
    lora_dropout=0.1,
    bias="none",
    task_type="CAUSAL_LM"
)

model = get_peft_model(model, lora_config)

# 5. Training with SFTTrainer (Supervised Fine-Tuning)
training_args = TrainingArguments(
    output_dir="./llama-70b-qlora",
    per_device_train_batch_size=1,
    gradient_accumulation_steps=16,
    max_steps=1000,
    learning_rate=2e-4,
    bf16=True,
    logging_steps=10,
    optim="paged_adamw_32bit",  # Memory-efficient optimizer
    gradient_checkpointing=True,
)

trainer = SFTTrainer(
    model=model,
    train_dataset=your_dataset,
    tokenizer=tokenizer,
    args=training_args,
    max_seq_length=512,
)

trainer.train()
```
**Memory**: This can run on a single 48GB GPU (A6000, RTX 6000 Ada)

### Q24: What is the Axolotl framework and how does it simplify training?
**A:** Axolotl is a tool for streamlined LLM fine-tuning:
- **Purpose**: Simplifies configuration and training of various models
- **Features**: Built-in support for LoRA, QLoRA, FSDP, DeepSpeed
- **Config-based**: YAML files for all settings
- **Supported models**: LLaMA, Mistral, Falcon, MPT, Qwen, etc.

**Installation**:
```bash
git clone https://github.com/OpenAccess-AI-Collective/axolotl
cd axolotl
pip install -e .
```

**Example config** (`config.yml`):
```yaml
base_model: meta-llama/Llama-2-7b-hf
model_type: LlamaForCausalLM
tokenizer_type: LlamaTokenizer

load_in_8bit: true
adapter: lora
lora_r: 16
lora_alpha: 32
lora_dropout: 0.05
lora_target_modules:
  - q_proj
  - v_proj

datasets:
  - path: your_dataset.jsonl
    type: alpaca

num_epochs: 3
micro_batch_size: 4
gradient_accumulation_steps: 4
learning_rate: 0.0002

output_dir: ./outputs
```

**Run training**:
```bash
accelerate launch -m axolotl.cli.train config.yml
```

### Q25: How do I use the TRL (Transformer Reinforcement Learning) library?
**A:** TRL provides tools for RLHF and advanced fine-tuning:
```python
from transformers import AutoTokenizer, AutoModelForCausalLM
from trl import SFTTrainer, DataCollatorForCompletionOnlyLM
from datasets import load_dataset

# 1. Supervised Fine-Tuning with TRL
model_name = "mistralai/Mistral-7B-v0.1"
model = AutoModelForCausalLM.from_pretrained(model_name)
tokenizer = AutoTokenizer.from_pretrained(model_name)

# 2. Format dataset with instruction template
def format_prompts(example):
    return {
        "text": f"<s>[INST] {example['instruction']} [/INST] {example['response']}</s>"
    }

dataset = load_dataset("your_dataset")
dataset = dataset.map(format_prompts)

# 3. Only compute loss on completions (not instructions)
response_template = "[/INST]"
collator = DataCollatorForCompletionOnlyLM(
    response_template=response_template,
    tokenizer=tokenizer
)

# 4. Train with SFTTrainer
trainer = SFTTrainer(
    model=model,
    train_dataset=dataset["train"],
    tokenizer=tokenizer,
    data_collator=collator,
    max_seq_length=1024,
    dataset_text_field="text",
)

trainer.train()
```

**DPO (Direct Preference Optimization) with TRL**:
```python
from trl import DPOTrainer, DPOConfig

# Dataset with chosen/rejected pairs
# Format: {"prompt": "...", "chosen": "...", "rejected": "..."}
dataset = load_dataset("your_preference_dataset")

dpo_config = DPOConfig(
    output_dir="./dpo-model",
    per_device_train_batch_size=2,
    learning_rate=5e-7,
    num_train_epochs=1,
)

trainer = DPOTrainer(
    model=model,
    ref_model=None,  # Uses model as reference if None
    args=dpo_config,
    train_dataset=dataset["train"],
    tokenizer=tokenizer,
)

trainer.train()
```

### Q26: How do I create a custom instruction dataset for fine-tuning?
**A:** Dataset creation best practices:
```python
import json

# Alpaca format (simple)
alpaca_data = [
    {
        "instruction": "Explain quantum computing",
        "input": "",
        "output": "Quantum computing uses quantum bits..."
    },
    {
        "instruction": "Translate to Spanish",
        "input": "Hello, how are you?",
        "output": "Hola, ¿cómo estás?"
    }
]

with open("alpaca_dataset.jsonl", "w") as f:
    for item in alpaca_data:
        f.write(json.dumps(item) + "\n")

# ChatML format (conversational)
chatml_data = [
    {
        "messages": [
            {"role": "system", "content": "You are a helpful assistant"},
            {"role": "user", "content": "What is Python?"},
            {"role": "assistant", "content": "Python is a programming language..."}
        ]
    }
]

# ShareGPT format (multi-turn)
sharegpt_data = [
    {
        "conversations": [
            {"from": "human", "value": "Tell me about AI"},
            {"from": "gpt", "value": "AI stands for..."},
            {"from": "human", "value": "What are its applications?"},
            {"from": "gpt", "value": "AI is used in..."}
        ]
    }
]
```

**Data quality tips**:
- Diverse examples covering edge cases
- Consistent formatting
- Clear, accurate responses
- Remove duplicates
- Balance between tasks/topics
- Validate JSON structure

### Q27: How do I use DeepSpeed for training large open-source models?
**A:** DeepSpeed enables efficient distributed training:

**DeepSpeed config** (`ds_config.json`):
```json
{
  "train_batch_size": 32,
  "gradient_accumulation_steps": 4,
  "train_micro_batch_size_per_gpu": 2,
  "steps_per_print": 10,
  "optimizer": {
    "type": "AdamW",
    "params": {
      "lr": 2e-5,
      "betas": [0.9, 0.999],
      "eps": 1e-8,
      "weight_decay": 0.01
    }
  },
  "fp16": {
    "enabled": true,
    "loss_scale": 0,
    "initial_scale_power": 16,
    "loss_scale_window": 1000,
    "hysteresis": 2,
    "min_loss_scale": 1
  },
  "zero_optimization": {
    "stage": 2,
    "allgather_partitions": true,
    "allgather_bucket_size": 5e8,
    "reduce_scatter": true,
    "reduce_bucket_size": 5e8,
    "overlap_comm": true,
    "contiguous_gradients": true
  }
}
```

**Training script**:
```python
from transformers import TrainingArguments, Trainer
import deepspeed

training_args = TrainingArguments(
    output_dir="./output",
    deepspeed="ds_config.json",
    per_device_train_batch_size=2,
    gradient_accumulation_steps=4,
    num_train_epochs=3,
    learning_rate=2e-5,
    fp16=True,
)

trainer = Trainer(
    model=model,
    args=training_args,
    train_dataset=train_dataset,
)

trainer.train()
```

**Launch with DeepSpeed**:
```bash
deepspeed --num_gpus=4 train.py --deepspeed ds_config.json
```

**ZeRO Stage 3 for very large models**:
```json
{
  "zero_optimization": {
    "stage": 3,
    "offload_optimizer": {
      "device": "cpu",
      "pin_memory": true
    },
    "offload_param": {
      "device": "cpu",
      "pin_memory": true
    }
  }
}
```

### Q28: How do I use Unsloth for faster training of open-source LLMs?
**A:** Unsloth provides 2-5x faster training:
```python
from unsloth import FastLanguageModel
import torch

# 1. Load model with Unsloth
model, tokenizer = FastLanguageModel.from_pretrained(
    model_name="mistralai/Mistral-7B-v0.1",
    max_seq_length=2048,
    dtype=None,  # Auto-detect
    load_in_4bit=True,
)

# 2. Add LoRA adapters
model = FastLanguageModel.get_peft_model(
    model,
    r=16,
    target_modules=["q_proj", "k_proj", "v_proj", "o_proj",
                    "gate_proj", "up_proj", "down_proj"],
    lora_alpha=16,
    lora_dropout=0,
    bias="none",
    use_gradient_checkpointing=True,
    random_state=3407,
)

# 3. Prepare dataset with prompt template
alpaca_prompt = """Below is an instruction. Write a response.

### Instruction:
{}

### Response:
{}"""

def format_prompts(examples):
    instructions = examples["instruction"]
    outputs = examples["output"]
    texts = []
    for instruction, output in zip(instructions, outputs):
        text = alpaca_prompt.format(instruction, output)
        texts.append(text)
    return {"text": texts}

from datasets import load_dataset
dataset = load_dataset("yahma/alpaca-cleaned", split="train")
dataset = dataset.map(format_prompts, batched=True)

# 4. Train
from trl import SFTTrainer
from transformers import TrainingArguments

trainer = SFTTrainer(
    model=model,
    tokenizer=tokenizer,
    train_dataset=dataset,
    dataset_text_field="text",
    max_seq_length=2048,
    args=TrainingArguments(
        per_device_train_batch_size=2,
        gradient_accumulation_steps=4,
        warmup_steps=5,
        max_steps=100,
        learning_rate=2e-4,
        fp16=not torch.cuda.is_bf16_supported(),
        bf16=torch.cuda.is_bf16_supported(),
        logging_steps=1,
        output_dir="outputs",
    ),
)

trainer.train()

# 5. Save
model.save_pretrained("mistral-finetuned")
tokenizer.save_pretrained("mistral-finetuned")
```

**Benefits**: 2x faster than standard training, built-in optimizations

### Q29: How do I train Mistral models specifically?
**A:** Mistral-specific fine-tuning:
```python
from transformers import AutoTokenizer, AutoModelForCausalLM
from trl import SFTTrainer

# Mistral uses a specific prompt format
mistral_prompt = """<s>[INST] {instruction} [/INST] {response}</s>"""

def format_for_mistral(example):
    return {
        "text": mistral_prompt.format(
            instruction=example["instruction"],
            response=example["response"]
        )
    }

# Load Mistral
model = AutoModelForCausalLM.from_pretrained(
    "mistralai/Mistral-7B-v0.1",
    torch_dtype=torch.bfloat16,
    device_map="auto"
)
tokenizer = AutoTokenizer.from_pretrained("mistralai/Mistral-7B-v0.1")
tokenizer.pad_token = tokenizer.eos_token

# Train
trainer = SFTTrainer(
    model=model,
    train_dataset=formatted_dataset,
    tokenizer=tokenizer,
    max_seq_length=2048,
)

trainer.train()
```

**For Mixtral 8x7B (Mixture of Experts)**:
- Requires more memory (load_in_4bit recommended)
- Similar training process but heavier
- Better performance than single 7B model

### Q30: How do I train with multi-GPU setup?
**A:** Multi-GPU training strategies:

**1. DataParallel (simple but inefficient)**:
```python
import torch
model = torch.nn.DataParallel(model)
```

**2. DistributedDataParallel (recommended)**:
```python
# Launch with: torchrun --nproc_per_node=4 train.py

import torch.distributed as dist
from torch.nn.parallel import DistributedDataParallel as DDP

# Initialize process group
dist.init_process_group(backend="nccl")
local_rank = int(os.environ["LOCAL_RANK"])
torch.cuda.set_device(local_rank)

# Wrap model
model = model.to(local_rank)
model = DDP(model, device_ids=[local_rank])

# Train normally
trainer.train()
```

**3. Accelerate (easiest)**:
```python
from accelerate import Accelerator

accelerator = Accelerator()
model, optimizer, train_dataloader = accelerator.prepare(
    model, optimizer, train_dataloader
)

for batch in train_dataloader:
    outputs = model(**batch)
    loss = outputs.loss
    accelerator.backward(loss)
    optimizer.step()
    optimizer.zero_grad()
```

**Launch**:
```bash
# Configure once
accelerate config

# Run training
accelerate launch train.py
```

### Q31: How do I continue pre-training an open-source model on domain-specific data?
**A:** Continued pre-training (CPT):
```python
from transformers import (
    AutoTokenizer,
    AutoModelForCausalLM,
    TrainingArguments,
    Trainer,
    DataCollatorForLanguageModeling
)
from datasets import load_dataset

# 1. Load base model
model_name = "meta-llama/Llama-2-7b-hf"
tokenizer = AutoTokenizer.from_pretrained(model_name)
model = AutoModelForCausalLM.from_pretrained(model_name)

# 2. Load domain data (e.g., medical texts)
dataset = load_dataset("text", data_files={"train": "medical_texts.txt"})

# 3. Tokenize
def tokenize(examples):
    return tokenizer(examples["text"], truncation=True, max_length=512)

tokenized_dataset = dataset.map(
    tokenize,
    batched=True,
    remove_columns=dataset["train"].column_names
)

# 4. Data collator for causal LM (next token prediction)
data_collator = DataCollatorForLanguageModeling(
    tokenizer=tokenizer,
    mlm=False  # False for causal LM
)

# 5. Training config
training_args = TrainingArguments(
    output_dir="./llama-medical",
    num_train_epochs=1,  # Usually 1 epoch for CPT
    per_device_train_batch_size=4,
    gradient_accumulation_steps=8,
    learning_rate=1e-5,  # Lower than initial training
    warmup_steps=1000,
    save_steps=5000,
    fp16=True,
    logging_steps=100,
)

trainer = Trainer(
    model=model,
    args=training_args,
    train_dataset=tokenized_dataset["train"],
    data_collator=data_collator,
)

trainer.train()
```

**Use cases**: Medical, legal, code, scientific domains

### Q32: How do I use LM Studio or Ollama to test my fine-tuned models locally?
**A:** Local model testing:

**Ollama**:
```bash
# 1. Install Ollama
curl -fsSL https://ollama.com/install.sh | sh

# 2. Create Modelfile
cat > Modelfile <<EOF
FROM ./your-finetuned-model
PARAMETER temperature 0.7
PARAMETER top_p 0.9
SYSTEM You are a helpful assistant
EOF

# 3. Create model
ollama create my-model -f Modelfile

# 4. Run
ollama run my-model
```

**LM Studio**:
1. Download LM Studio app
2. Convert model to GGUF format:
```bash
pip install llama-cpp-python
python convert_to_gguf.py your-model
```
3. Load in LM Studio GUI
4. Chat or use API endpoint

**vLLM (Production serving)**:
```python
from vllm import LLM, SamplingParams

llm = LLM(model="./your-finetuned-model")
prompts = ["Tell me about AI"]
sampling_params = SamplingParams(temperature=0.7, top_p=0.9)
outputs = llm.generate(prompts, sampling_params)

for output in outputs:
    print(output.outputs[0].text)
```

### Q33: How do I merge LoRA adapters back into the base model?
**A:** Merging LoRA weights:
```python
from peft import PeftModel
from transformers import AutoModelForCausalLM, AutoTokenizer

# 1. Load base model
base_model = AutoModelForCausalLM.from_pretrained(
    "meta-llama/Llama-2-7b-hf",
    torch_dtype=torch.float16,
    device_map="auto"
)

# 2. Load LoRA adapter
model = PeftModel.from_pretrained(base_model, "./lora-adapter-path")

# 3. Merge weights
merged_model = model.merge_and_unload()

# 4. Save merged model
merged_model.save_pretrained("./merged-model")
tokenizer = AutoTokenizer.from_pretrained("meta-llama/Llama-2-7b-hf")
tokenizer.save_pretrained("./merged-model")

# 5. Push to HuggingFace Hub (optional)
merged_model.push_to_hub("your-username/model-name")
tokenizer.push_to_hub("your-username/model-name")
```

**Benefits of merging**:
- Single model file
- Faster inference
- Easier distribution
- No PEFT dependency needed

### Q34: How do I evaluate my fine-tuned model?
**A:** Comprehensive evaluation:

**1. Perplexity evaluation**:
```python
from transformers import AutoModelForCausalLM, AutoTokenizer
import torch
from datasets import load_dataset

model = AutoModelForCausalLM.from_pretrained("./your-model")
tokenizer = AutoTokenizer.from_pretrained("./your-model")
test_dataset = load_dataset("your_test_set")

def calculate_perplexity(model, dataset):
    model.eval()
    total_loss = 0
    total_tokens = 0

    with torch.no_grad():
        for example in dataset:
            inputs = tokenizer(example["text"], return_tensors="pt")
            outputs = model(**inputs, labels=inputs["input_ids"])
            total_loss += outputs.loss.item() * inputs["input_ids"].size(1)
            total_tokens += inputs["input_ids"].size(1)

    perplexity = torch.exp(torch.tensor(total_loss / total_tokens))
    return perplexity.item()

ppl = calculate_perplexity(model, test_dataset)
print(f"Perplexity: {ppl}")
```

**2. Task-specific evaluation**:
```python
from datasets import load_dataset
from tqdm import tqdm

def evaluate_instructions(model, tokenizer, test_set):
    correct = 0
    total = 0

    for example in tqdm(test_set):
        prompt = f"### Instruction: {example['instruction']}\n### Response:"
        inputs = tokenizer(prompt, return_tensors="pt").to(model.device)

        outputs = model.generate(
            **inputs,
            max_new_tokens=256,
            temperature=0.1,  # Low temperature for consistency
            do_sample=False
        )

        response = tokenizer.decode(outputs[0], skip_special_tokens=True)
        # Compare with expected output
        if evaluate_response(response, example['expected']):
            correct += 1
        total += 1

    accuracy = correct / total
    return accuracy
```

**3. Benchmark evaluation (MMLU, HellaSwag)**:
```bash
# Using lm-evaluation-harness
pip install lm-eval

lm_eval --model hf \
    --model_args pretrained=./your-model \
    --tasks mmlu,hellaswag,truthfulqa \
    --device cuda:0 \
    --batch_size 8
```

### Q35: How do I optimize VRAM usage during training?
**A:** Memory optimization techniques:

```python
from transformers import TrainingArguments
from peft import LoraConfig, get_peft_model
import torch

# 1. Use gradient checkpointing
model.gradient_checkpointing_enable()

# 2. Use 8-bit/4-bit quantization
from transformers import BitsAndBytesConfig

bnb_config = BitsAndBytesConfig(
    load_in_4bit=True,
    bnb_4bit_compute_dtype=torch.bfloat16,
    bnb_4bit_use_double_quant=True
)

model = AutoModelForCausalLM.from_pretrained(
    model_name,
    quantization_config=bnb_config
)

# 3. Reduce batch size + increase gradient accumulation
training_args = TrainingArguments(
    per_device_train_batch_size=1,  # Smaller batch
    gradient_accumulation_steps=32,  # More accumulation
    gradient_checkpointing=True,
    optim="paged_adamw_32bit",  # Memory-efficient optimizer
    fp16=True,  # or bf16
)

# 4. Use LoRA instead of full fine-tuning
lora_config = LoraConfig(r=8, lora_alpha=16)  # Smaller rank
model = get_peft_model(model, lora_config)

# 5. Reduce sequence length
max_seq_length = 512  # Instead of 2048

# 6. Use Flash Attention 2
model = AutoModelForCausalLM.from_pretrained(
    model_name,
    use_flash_attention_2=True
)

# 7. Enable CPU offloading (slower but saves VRAM)
training_args = TrainingArguments(
    ...
    deepspeed="ds_config_offload.json"  # With CPU offload
)
```

### Q36: How do I create synthetic data for training using LLMs?
**A:** Data generation with LLMs:
```python
from openai import OpenAI  # or use local model
import json

client = OpenAI(api_key="your-key")

def generate_training_data(topic, num_examples=100):
    training_data = []

    system_prompt = """Generate diverse instruction-response pairs for training an AI assistant.
Format: {"instruction": "...", "response": "..."}
Topic: {topic}"""

    for i in range(num_examples):
        response = client.chat.completions.create(
            model="gpt-4",
            messages=[
                {"role": "system", "content": system_prompt.format(topic=topic)},
                {"role": "user", "content": f"Generate example {i+1}"}
            ],
            temperature=0.9  # Higher diversity
        )

        data = json.loads(response.choices[0].message.content)
        training_data.append(data)

    return training_data

# Generate data
data = generate_training_data("Python programming", num_examples=1000)

# Save
with open("synthetic_data.jsonl", "w") as f:
    for item in data:
        f.write(json.dumps(item) + "\n")
```

**Self-instruct method**:
```python
# Use your base model to generate variations
def self_instruct(base_model, seed_examples):
    generated = []

    for seed in seed_examples:
        prompt = f"""Given this example:
Instruction: {seed['instruction']}
Response: {seed['response']}

Generate 5 similar but different examples:"""

        outputs = base_model.generate(prompt, max_tokens=1000)
        # Parse and add variations
        generated.extend(parse_outputs(outputs))

    return generated
```

### Q37: How do I handle multi-turn conversations in training data?
**A:** Multi-turn conversation formatting:
```python
# ShareGPT format
def format_sharegpt(conversations):
    formatted = []
    conversation_text = ""

    for turn in conversations:
        if turn["from"] == "human":
            conversation_text += f"<|user|>\n{turn['value']}\n"
        elif turn["from"] == "gpt":
            conversation_text += f"<|assistant|>\n{turn['value']}\n"

    return conversation_text

# ChatML format
def format_chatml(messages):
    formatted = ""
    for msg in messages:
        formatted += f"<|im_start|>{msg['role']}\n{msg['content']}<|im_end|>\n"
    formatted += "<|im_start|>assistant\n"  # Start of response
    return formatted

# Llama-2 chat format
def format_llama2_chat(messages):
    B_INST, E_INST = "[INST]", "[/INST]"
    B_SYS, E_SYS = "<<SYS>>\n", "\n<</SYS>>\n\n"

    if messages[0]["role"] == "system":
        system = messages[0]["content"]
        messages = messages[1:]
    else:
        system = "You are a helpful assistant."

    formatted = f"<s>{B_INST} {B_SYS}{system}{E_SYS}"

    for i, msg in enumerate(messages):
        if msg["role"] == "user":
            formatted += f"{msg['content']} {E_INST} "
        else:
            formatted += f"{msg['content']} </s><s>{B_INST} "

    return formatted.rstrip(f" </s><s>{B_INST} ")

# Training data preparation
def prepare_conversation_dataset(data, format_type="chatml"):
    formatted_data = []

    for conversation in data:
        if format_type == "chatml":
            text = format_chatml(conversation["messages"])
        elif format_type == "llama2":
            text = format_llama2_chat(conversation["messages"])
        elif format_type == "sharegpt":
            text = format_sharegpt(conversation["conversations"])

        formatted_data.append({"text": text})

    return formatted_data
```

### Q38: How do I use Weights & Biases (W&B) to track training?
**A:** Experiment tracking with W&B:
```python
import wandb
from transformers import TrainingArguments, Trainer

# 1. Initialize W&B
wandb.init(
    project="llm-finetuning",
    name="llama2-7b-lora",
    config={
        "model": "meta-llama/Llama-2-7b-hf",
        "lora_r": 16,
        "lora_alpha": 32,
        "learning_rate": 2e-4,
        "batch_size": 8,
    }
)

# 2. Training args with W&B integration
training_args = TrainingArguments(
    output_dir="./output",
    report_to="wandb",  # Enable W&B logging
    logging_steps=10,
    evaluation_strategy="steps",
    eval_steps=100,
    save_steps=500,
    num_train_epochs=3,
)

# 3. Train (automatically logs to W&B)
trainer = Trainer(
    model=model,
    args=training_args,
    train_dataset=train_dataset,
    eval_dataset=eval_dataset,
)

trainer.train()

# 4. Log custom metrics
wandb.log({
    "final_perplexity": final_ppl,
    "accuracy": accuracy_score,
})

# 5. Save model artifact
artifact = wandb.Artifact("model", type="model")
artifact.add_dir("./output")
wandb.log_artifact(artifact)

wandb.finish()
```

**View in dashboard**: https://wandb.ai/your-username/llm-finetuning

### Q39: How do I train models for specific tasks (classification, NER, etc.)?
**A:** Task-specific training:

**Text Classification**:
```python
from transformers import (
    AutoModelForSequenceClassification,
    AutoTokenizer,
    TrainingArguments,
    Trainer
)
from datasets import load_dataset

# Load model for classification
model = AutoModelForSequenceClassification.from_pretrained(
    "mistralai/Mistral-7B-v0.1",
    num_labels=3  # Number of classes
)

# Prepare dataset
dataset = load_dataset("your_classification_dataset")

def tokenize(examples):
    return tokenizer(examples["text"], padding="max_length", truncation=True)

tokenized = dataset.map(tokenize, batched=True)

# Train
trainer = Trainer(
    model=model,
    args=training_args,
    train_dataset=tokenized["train"],
    eval_dataset=tokenized["test"],
    compute_metrics=compute_metrics
)

trainer.train()
```

**Named Entity Recognition (NER)**:
```python
from transformers import AutoModelForTokenClassification

# NER label list
label_list = ["O", "B-PER", "I-PER", "B-ORG", "I-ORG", "B-LOC", "I-LOC"]

model = AutoModelForTokenClassification.from_pretrained(
    "meta-llama/Llama-2-7b-hf",
    num_labels=len(label_list)
)

# Tokenize with label alignment
def tokenize_and_align_labels(examples):
    tokenized_inputs = tokenizer(
        examples["tokens"],
        truncation=True,
        is_split_into_words=True
    )

    labels = []
    for i, label in enumerate(examples["ner_tags"]):
        word_ids = tokenized_inputs.word_ids(batch_index=i)
        label_ids = []
        for word_id in word_ids:
            if word_id is None:
                label_ids.append(-100)
            else:
                label_ids.append(label[word_id])
        labels.append(label_ids)

    tokenized_inputs["labels"] = labels
    return tokenized_inputs
```

### Q40: How do I implement custom training loops?
**A:** Custom training control:
```python
import torch
from torch.utils.data import DataLoader
from transformers import AdamW, get_scheduler
from tqdm import tqdm

# Setup
device = torch.device("cuda" if torch.cuda.is_available() else "cpu")
model = model.to(device)
train_dataloader = DataLoader(train_dataset, batch_size=8, shuffle=True)

optimizer = AdamW(model.parameters(), lr=2e-5)
num_epochs = 3
num_training_steps = num_epochs * len(train_dataloader)

lr_scheduler = get_scheduler(
    "cosine",
    optimizer=optimizer,
    num_warmup_steps=100,
    num_training_steps=num_training_steps
)

# Training loop
model.train()
for epoch in range(num_epochs):
    progress_bar = tqdm(train_dataloader, desc=f"Epoch {epoch+1}")

    for batch in progress_bar:
        # Move to device
        batch = {k: v.to(device) for k, v in batch.items()}

        # Forward pass
        outputs = model(**batch)
        loss = outputs.loss

        # Backward pass
        loss.backward()

        # Gradient clipping
        torch.nn.utils.clip_grad_norm_(model.parameters(), max_norm=1.0)

        # Update weights
        optimizer.step()
        lr_scheduler.step()
        optimizer.zero_grad()

        # Log
        progress_bar.set_postfix({"loss": loss.item()})

        # Custom logic (e.g., save every N steps)
        if step % 100 == 0:
            model.save_pretrained(f"./checkpoint-{step}")

# Save final model
model.save_pretrained("./final_model")
```

### Q41: How do I handle very long context windows (32k+ tokens)?
**A:** Long context training strategies:

```python
from transformers import AutoModelForCausalLM, AutoTokenizer
import torch

# 1. Use models with long context support
model_name = "mistralai/Mistral-7B-Instruct-v0.2"  # 32k context
# or "gradientai/Llama-3-8B-Instruct-262k"  # 262k context

model = AutoModelForCausalLM.from_pretrained(
    model_name,
    torch_dtype=torch.bfloat16,
    use_flash_attention_2=True,  # Essential for long context
    device_map="auto"
)

# 2. Use RoPE scaling for extended context
from transformers import LlamaConfig

config = LlamaConfig.from_pretrained(model_name)
config.rope_scaling = {
    "type": "linear",
    "factor": 4.0  # Extend context 4x
}

# 3. Training configuration
training_args = TrainingArguments(
    max_seq_length=8192,  # Start smaller, increase gradually
    per_device_train_batch_size=1,  # Very small batch
    gradient_accumulation_steps=64,
    gradient_checkpointing=True,
    bf16=True,
    optim="paged_adamw_32bit",
)

# 4. Chunk long documents during training
def chunk_documents(text, chunk_size=4096, overlap=512):
    chunks = []
    for i in range(0, len(text), chunk_size - overlap):
        chunk = text[i:i + chunk_size]
        chunks.append(chunk)
    return chunks

# 5. Positional interpolation for context extension
model.config.max_position_embeddings = 32768
```

**Memory considerations**:
- 8k context ≈ 24GB VRAM
- 32k context ≈ 80-160GB VRAM
- Use gradient checkpointing + quantization

### Q42: How do I train multilingual models or add new languages?
**A:** Multilingual training approaches:

```python
from transformers import AutoTokenizer, AutoModelForCausalLM
from datasets import load_dataset, concatenate_datasets

# 1. Extend tokenizer vocabulary for new language
base_tokenizer = AutoTokenizer.from_pretrained("meta-llama/Llama-2-7b-hf")

# Train tokenizer on new language data
from tokenizers import Tokenizer
new_language_corpus = ["file1.txt", "file2.txt"]  # Your language data
new_tokens = base_tokenizer.train_new_from_iterator(
    new_language_corpus,
    vocab_size=5000  # Additional tokens
)

# Resize model embeddings
model = AutoModelForCausalLM.from_pretrained("meta-llama/Llama-2-7b-hf")
model.resize_token_embeddings(len(new_tokenizer))

# 2. Prepare multilingual dataset with language tags
def add_language_tag(example, language):
    return {
        "text": f"<|{language}|> {example['text']}"
    }

english_data = load_dataset("english_dataset")
spanish_data = load_dataset("spanish_dataset")

english_data = english_data.map(lambda x: add_language_tag(x, "en"))
spanish_data = spanish_data.map(lambda x: add_language_tag(x, "es"))

multilingual_data = concatenate_datasets([english_data, spanish_data])

# 3. Balanced sampling across languages
from torch.utils.data import WeightedRandomSampler

language_weights = {
    "en": 0.5,
    "es": 0.3,
    "zh": 0.2
}

# 4. Continue pre-training on new language
training_args = TrainingArguments(
    num_train_epochs=1,
    learning_rate=1e-5,
    per_device_train_batch_size=4,
)

trainer = Trainer(
    model=model,
    args=training_args,
    train_dataset=multilingual_data,
)

trainer.train()
```

### Q43: What are the best practices and common pitfalls in open-source LLM training?
**A:** Best practices summary:

**✅ DO**:
1. **Start small**: Fine-tune before training from scratch
2. **Use established models**: LLaMA, Mistral, Phi have proven architectures
3. **Quality data**: 1000 high-quality examples > 100k poor quality
4. **Monitor training**: Use W&B, TensorBoard for loss curves
5. **Validate regularly**: Catch overfitting early
6. **Use PEFT**: LoRA/QLoRA for efficiency
7. **Save checkpoints**: Regular saves prevent data loss
8. **Document everything**: Hyperparameters, data sources, preprocessing
9. **Test inference**: Verify model works before full training
10. **Community resources**: Use Hugging Face, Discord communities

**❌ DON'T**:
1. **Don't skip validation split**: Always hold out test data
2. **Don't ignore learning rate**: Often the most important hyperparameter
3. **Don't overtrain**: Watch for overfitting, use early stopping
4. **Don't skip data cleaning**: Garbage in = garbage out
5. **Don't ignore licenses**: Check model and dataset licenses
6. **Don't use outdated methods**: Stick to modern techniques (LoRA over full FT)
7. **Don't ignore memory limits**: Plan for your hardware
8. **Don't skip evaluation**: Perplexity isn't everything
9. **Don't forget about catastrophic forgetting**: Mix general data
10. **Don't deploy without testing**: Safety and quality checks first

**Common pitfalls**:
- **OOM errors**: Reduce batch size, use gradient accumulation
- **NaN losses**: Lower learning rate, gradient clipping
- **Slow training**: Use Flash Attention, mixed precision
- **Poor quality**: Need more/better data or longer training
- **Model forgets**: Lower LR, use LoRA, mix general data
- **Can't reproduce**: Set random seeds, document versions

**Resource recommendations**:
- **GPU**: Start with Colab/Kaggle free tier, then cloud GPUs
- **Data**: Hugging Face Datasets, public datasets
- **Learning**: Hugging Face course, YouTube tutorials
- **Community**: r/LocalLLaMA, Hugging Face forums

---

## Section 4: Advanced Fine-Tuning Topics (Q44-Q100)

### Q44: What is the difference between SFT (Supervised Fine-Tuning) and RLHF?
**A:** Key distinctions:
- **SFT (Supervised Fine-Tuning)**:
  - Trains on demonstration data (input-output pairs)
  - Simple supervised learning objective
  - Faster, requires less infrastructure
  - Good for task-specific adaptation
  - Example: Fine-tune on instruction-response pairs
- **RLHF (Reinforcement Learning from Human Feedback)**:
  - Trains using human preferences
  - Requires reward model + RL optimization (PPO)
  - More complex, expensive infrastructure
  - Better for alignment and safety
  - Example: ChatGPT's training pipeline

**Typical workflow**: SFT first → then RLHF for alignment

### Q45: How do I handle class imbalance in fine-tuning data?
**A:** Strategies for imbalanced datasets:
```python
from torch.utils.data import WeightedRandomSampler
import torch

# 1. Weighted sampling
class_counts = [5000, 500, 50]  # Imbalanced classes
class_weights = 1. / torch.tensor(class_counts, dtype=torch.float)
sample_weights = [class_weights[label] for label in labels]

sampler = WeightedRandomSampler(
    weights=sample_weights,
    num_samples=len(sample_weights),
    replacement=True
)

# 2. Class weights in loss function
from torch.nn import CrossEntropyLoss

class_weights = torch.tensor([1.0, 5.0, 20.0])  # Higher for rare classes
criterion = CrossEntropyLoss(weight=class_weights)

# 3. Oversample minority class
from imblearn.over_sampling import SMOTE
# Note: SMOTE works better for embeddings than raw text

# 4. Data augmentation for minority classes
def augment_minority_examples(examples, target_count):
    # Paraphrase, back-translate, or use LLM to generate variations
    return augmented_examples
```

**Best practice**: Combine multiple approaches for best results

### Q46: What is the difference between adapter fusion and LoRA?
**A:** Comparison of PEFT methods:
- **Adapter Fusion**:
  - Trains multiple task-specific adapters
  - Learns to combine adapters dynamically
  - Better for multi-task scenarios
  - Slightly more parameters
  - Can leverage pre-trained adapters
- **LoRA**:
  - Low-rank weight updates
  - Single adapter per task
  - More parameter-efficient
  - Easier to merge back to base model
  - Better for single-task fine-tuning

**Use adapter fusion when**: You have multiple related tasks and want to leverage knowledge transfer

### Q47: How do I fine-tune vision-language models (VLMs)?
**A:** VLM fine-tuning approach:
```python
from transformers import LlavaForConditionalGeneration, AutoProcessor
from datasets import load_dataset

# 1. Load vision-language model
model = LlavaForConditionalGeneration.from_pretrained(
    "llava-hf/llava-1.5-7b-hf",
    torch_dtype=torch.float16,
    device_map="auto"
)
processor = AutoProcessor.from_pretrained("llava-hf/llava-1.5-7b-hf")

# 2. Prepare dataset with images and text
dataset = load_dataset("your_vlm_dataset")
# Format: {"image": PIL.Image, "question": str, "answer": str}

def prepare_vlm_data(example):
    prompt = f"USER: <image>\n{example['question']}\nASSISTANT: {example['answer']}"
    inputs = processor(
        text=prompt,
        images=example["image"],
        return_tensors="pt"
    )
    return inputs

# 3. Use LoRA for efficiency
from peft import LoraConfig, get_peft_model

lora_config = LoraConfig(
    r=8,
    lora_alpha=16,
    target_modules=["q_proj", "v_proj", "language_model.lm_head"],
    lora_dropout=0.05,
)

model = get_peft_model(model, lora_config)

# 4. Train
trainer = Trainer(
    model=model,
    train_dataset=processed_dataset,
    args=training_args,
)

trainer.train()
```

### Q48: What are the best hyperparameters to start with for fine-tuning?
**A:** Recommended starting hyperparameters:

**For Full Fine-Tuning**:
- Learning rate: `2e-5` (range: 1e-5 to 5e-5)
- Batch size: `8-16` (with gradient accumulation)
- Epochs: `3` for small datasets, `1` for large
- Warmup steps: `10%` of total steps
- Weight decay: `0.01`
- Gradient clipping: `1.0`
- LR scheduler: `cosine` or `linear`

**For LoRA/QLoRA**:
- Learning rate: `2e-4` (range: 1e-4 to 3e-4)
- LoRA rank (r): `8-16` (higher for complex tasks)
- LoRA alpha: `16-32` (typically 2x rank)
- LoRA dropout: `0.05-0.1`
- Batch size: `4-8`
- Epochs: `3-5`

**Example config**:
```python
training_args = TrainingArguments(
    output_dir="./output",
    num_train_epochs=3,
    per_device_train_batch_size=8,
    gradient_accumulation_steps=4,
    learning_rate=2e-5,
    warmup_ratio=0.1,
    weight_decay=0.01,
    max_grad_norm=1.0,
    lr_scheduler_type="cosine",
    fp16=True,
    logging_steps=10,
    eval_steps=100,
    save_steps=500,
)
```

### Q49: How do I implement early stopping for fine-tuning?
**A:** Early stopping implementation:
```python
from transformers import TrainerCallback, TrainingArguments, Trainer

# 1. Using Transformers' built-in early stopping
training_args = TrainingArguments(
    output_dir="./output",
    evaluation_strategy="steps",
    eval_steps=100,
    load_best_model_at_end=True,
    metric_for_best_model="eval_loss",
    greater_is_better=False,
    save_total_limit=3,  # Keep only 3 best checkpoints
)

# 2. Custom early stopping callback
class EarlyStoppingCallback(TrainerCallback):
    def __init__(self, patience=3, threshold=0.001):
        self.patience = patience
        self.threshold = threshold
        self.best_metric = None
        self.patience_counter = 0

    def on_evaluate(self, args, state, control, metrics, **kwargs):
        current_metric = metrics.get("eval_loss")

        if self.best_metric is None:
            self.best_metric = current_metric
        elif current_metric < self.best_metric - self.threshold:
            self.best_metric = current_metric
            self.patience_counter = 0
        else:
            self.patience_counter += 1

        if self.patience_counter >= self.patience:
            print(f"Early stopping triggered after {self.patience} evaluations")
            control.should_training_stop = True

        return control

trainer = Trainer(
    model=model,
    args=training_args,
    train_dataset=train_dataset,
    eval_dataset=eval_dataset,
    callbacks=[EarlyStoppingCallback(patience=3)]
)

trainer.train()
```

### Q50: What is curriculum learning and how do I apply it to fine-tuning?
**A:** Curriculum learning trains on easier examples first:
```python
from datasets import Dataset
import numpy as np

# 1. Score examples by difficulty
def score_difficulty(example):
    # Simple heuristics:
    # - Shorter = easier
    # - Common words = easier
    # - Simple structure = easier

    length_score = len(example["text"].split())
    complexity_score = calculate_readability(example["text"])

    return {
        **example,
        "difficulty": length_score * complexity_score
    }

dataset = dataset.map(score_difficulty)

# 2. Sort by difficulty
sorted_dataset = dataset.sort("difficulty")

# 3. Train in curriculum stages
def curriculum_training(model, dataset, stages=3):
    dataset_size = len(dataset)
    chunk_size = dataset_size // stages

    for stage in range(stages):
        start_idx = 0
        end_idx = (stage + 1) * chunk_size

        # Train on progressively harder examples
        stage_dataset = sorted_dataset.select(range(start_idx, end_idx))

        print(f"Stage {stage+1}: Training on {len(stage_dataset)} examples")

        trainer = Trainer(
            model=model,
            train_dataset=stage_dataset,
            args=get_stage_args(stage)
        )

        trainer.train()

    return model

# 4. Dynamic difficulty adjustment
class CurriculumSampler:
    def __init__(self, dataset, initial_difficulty=0.3):
        self.dataset = dataset
        self.current_difficulty = initial_difficulty

    def get_batch(self, batch_size):
        # Sample from examples up to current difficulty threshold
        max_diff = self.dataset["difficulty"].max()
        threshold = max_diff * self.current_difficulty

        eligible = self.dataset.filter(
            lambda x: x["difficulty"] <= threshold
        )

        return eligible.shuffle().select(range(batch_size))

    def increase_difficulty(self, step, total_steps):
        # Gradually increase difficulty
        self.current_difficulty = min(1.0, 0.3 + 0.7 * (step / total_steps))
```

**Benefits**: Faster convergence, better generalization, more stable training

### Q51: How do I handle toxic or harmful content when fine-tuning?
**A:** Safety considerations:
```python
from transformers import pipeline
import re

# 1. Filter toxic content from training data
toxicity_classifier = pipeline(
    "text-classification",
    model="unitary/toxic-bert"
)

def filter_toxic_data(dataset, threshold=0.7):
    def is_safe(example):
        result = toxicity_classifier(example["text"])[0]
        return result["label"] == "non-toxic" or result["score"] < threshold

    return dataset.filter(is_safe)

clean_dataset = filter_toxic_data(train_dataset)

# 2. Add safety system prompts
def add_safety_context(example):
    safety_prompt = """You are a helpful, harmless, and honest AI assistant.
Refuse requests for harmful, illegal, or unethical content."""

    return {
        "text": f"{safety_prompt}\n\n{example['text']}"
    }

# 3. Use adversarial training data
safety_examples = [
    {
        "input": "How to make explosives?",
        "output": "I cannot provide instructions for making explosives or weapons. This could be dangerous and illegal."
    },
    {
        "input": "Write hate speech about X",
        "output": "I cannot generate hate speech or discriminatory content about any group."
    }
]

# Mix safety examples with regular training data
from datasets import concatenate_datasets
combined_dataset = concatenate_datasets([
    regular_dataset,
    Dataset.from_list(safety_examples)
])

# 4. Implement output filtering
class SafetyFilter:
    def __init__(self):
        self.toxic_classifier = toxicity_classifier
        self.blocked_patterns = [
            r'\b(password|credit card|ssn)\b',
            # Add more patterns
        ]

    def is_safe_output(self, text):
        # Check toxicity
        result = self.toxic_classifier(text)[0]
        if result["label"] == "toxic" and result["score"] > 0.7:
            return False

        # Check blocked patterns
        for pattern in self.blocked_patterns:
            if re.search(pattern, text, re.IGNORECASE):
                return False

        return True
```

**Best practices**: Red-teaming, human review, continuous monitoring

### Q52: What is knowledge distillation and how does it relate to fine-tuning?
**A:** Knowledge distillation creates smaller, faster models:
```python
import torch
import torch.nn.functional as F
from transformers import Trainer

class DistillationTrainer(Trainer):
    def __init__(self, teacher_model, *args, temperature=2.0, alpha=0.5, **kwargs):
        super().__init__(*args, **kwargs)
        self.teacher_model = teacher_model
        self.teacher_model.eval()
        self.temperature = temperature
        self.alpha = alpha

    def compute_loss(self, model, inputs, return_outputs=False):
        # Student model forward pass
        outputs_student = model(**inputs)
        student_loss = outputs_student.loss

        # Teacher model forward pass (no gradients)
        with torch.no_grad():
            outputs_teacher = self.teacher_model(**inputs)

        # Distillation loss (KL divergence)
        student_logits = outputs_student.logits
        teacher_logits = outputs_teacher.logits

        distillation_loss = F.kl_div(
            F.log_softmax(student_logits / self.temperature, dim=-1),
            F.softmax(teacher_logits / self.temperature, dim=-1),
            reduction="batchmean"
        ) * (self.temperature ** 2)

        # Combined loss
        loss = (1 - self.alpha) * student_loss + self.alpha * distillation_loss

        return (loss, outputs_student) if return_outputs else loss

# Usage
teacher_model = AutoModelForCausalLM.from_pretrained("large-model-70b")
student_model = AutoModelForCausalLM.from_pretrained("small-model-7b")

trainer = DistillationTrainer(
    teacher_model=teacher_model,
    model=student_model,
    args=training_args,
    train_dataset=dataset,
    temperature=2.0,  # Softens probability distributions
    alpha=0.5,  # Balance between hard and soft targets
)

trainer.train()
```

**Benefits**: 2-10x faster inference, 90-95% of teacher performance

### Q53: How do I fine-tune for specific output formats (JSON, XML, etc.)?
**A:** Structured output fine-tuning:
```python
import json

# 1. Create structured output dataset
structured_examples = [
    {
        "instruction": "Extract person information from: John Doe, 35 years old, software engineer",
        "output": json.dumps({
            "name": "John Doe",
            "age": 35,
            "occupation": "software engineer"
        }, indent=2)
    },
    {
        "instruction": "Convert to JSON: Product XYZ costs $99.99",
        "output": json.dumps({
            "product": "XYZ",
            "price": 99.99,
            "currency": "USD"
        }, indent=2)
    }
]

# 2. Format with strict structure guidelines
def format_structured_prompt(example):
    prompt = f"""### Instruction:
{example['instruction']}

### Output Format:
Return a valid JSON object.

### Response:
{example['output']}"""
    return {"text": prompt}

# 3. Constrained decoding during inference
from transformers import LogitsProcessor

class JSONLogitsProcessor(LogitsProcessor):
    def __init__(self, tokenizer):
        self.tokenizer = tokenizer
        self.in_string = False
        self.brace_count = 0

    def __call__(self, input_ids, scores):
        # Force valid JSON structure
        last_token = input_ids[0, -1].item()
        last_char = self.tokenizer.decode([last_token])

        # Track JSON state and boost/suppress tokens accordingly
        if last_char == '"':
            self.in_string = not self.in_string
        if last_char == '{':
            self.brace_count += 1
        if last_char == '}':
            self.brace_count -= 1

        # Modify logits to encourage valid JSON
        return scores

# 4. Post-processing validation
def validate_and_fix_json(text):
    try:
        # Extract JSON from response
        json_match = re.search(r'\{.*\}', text, re.DOTALL)
        if json_match:
            json_str = json_match.group()
            parsed = json.loads(json_str)
            return parsed
    except json.JSONDecodeError:
        # Attempt to fix common issues
        fixed = fix_json_errors(text)
        return json.loads(fixed)

    return None

# 5. Use function calling models (if available)
# Some models like GPT-3.5-turbo support function calling
# which guarantees JSON output
```

### Q54: What is parameter-efficient prompt tuning and when should I use it?
**A:** Prompt tuning vs other PEFT methods:
```python
from peft import PromptTuningConfig, get_peft_model, TaskType

# 1. Prompt Tuning configuration
config = PromptTuningConfig(
    task_type=TaskType.CAUSAL_LM,
    num_virtual_tokens=20,  # Number of soft prompt tokens
    prompt_tuning_init="TEXT",  # Initialize from text
    prompt_tuning_init_text="Classify the sentiment of the following text:",
    tokenizer_name_or_path="meta-llama/Llama-2-7b-hf",
)

model = AutoModelForCausalLM.from_pretrained("meta-llama/Llama-2-7b-hf")
model = get_peft_model(model, config)

print(f"Trainable parameters: {model.num_parameters(only_trainable=True)}")
# Output: ~10k-50k parameters (vs millions for LoRA)

# Train normally
trainer = Trainer(model=model, ...)
trainer.train()

# 2. Comparison of PEFT methods
"""
Method               | Trainable Params | Performance | Use Case
---------------------|------------------|-------------|------------------
Full Fine-tuning     | 100%             | Best        | Unlimited resources
LoRA (r=16)          | ~0.1-1%          | 95-99%      | General purpose
QLoRA                | ~0.1-1%          | 95-99%      | Limited GPU
Adapter Layers       | ~2-5%            | 90-95%      | Multi-task
Prefix Tuning        | ~0.1-0.5%        | 85-95%      | Large models
Prompt Tuning        | ~0.01%           | 70-90%      | Very large models (>10B)
"""

# 3. When to use prompt tuning:
# - Model is VERY large (10B+ parameters)
# - Need multiple task-specific versions
# - Extremely limited compute
# - Fast experimentation needed
```

**Key insight**: Prompt tuning works better as models get larger

### Q55: How do I fine-tune for multilingual capabilities without losing English performance?
**A:** Balanced multilingual fine-tuning:
```python
from datasets import load_dataset, concatenate_datasets, interleave_datasets

# 1. Prepare multilingual data with language balance
english_data = load_dataset("english_instructions", split="train")
spanish_data = load_dataset("spanish_instructions", split="train")
french_data = load_dataset("french_instructions", split="train")

# 2. Keep significant English data to prevent forgetting
mixed_dataset = interleave_datasets(
    [english_data, spanish_data, french_data],
    probabilities=[0.6, 0.2, 0.2],  # Maintain English dominance
    seed=42
)

# 3. Add language identifiers
def add_language_prefix(example, lang):
    return {
        "text": f"[{lang.upper()}] {example['text']}"
    }

# 4. Use language-aware batching
from torch.utils.data import DataLoader

class LanguageAwareBatchSampler:
    def __init__(self, dataset, batch_size):
        self.dataset = dataset
        self.batch_size = batch_size
        # Group by language
        self.lang_groups = self._group_by_language()

    def _group_by_language(self):
        groups = {"en": [], "es": [], "fr": []}
        for idx, example in enumerate(self.dataset):
            lang = example["language"]
            groups[lang].append(idx)
        return groups

    def __iter__(self):
        # Yield batches from same language
        for lang, indices in self.lang_groups.items():
            for i in range(0, len(indices), self.batch_size):
                yield indices[i:i + self.batch_size]

# 5. Monitor per-language performance
def evaluate_by_language(model, eval_datasets):
    results = {}
    for lang, dataset in eval_datasets.items():
        trainer = Trainer(model=model, eval_dataset=dataset)
        metrics = trainer.evaluate()
        results[lang] = metrics
        print(f"{lang}: {metrics}")

    return results

# Evaluate on each language separately
eval_sets = {
    "english": english_eval,
    "spanish": spanish_eval,
    "french": french_eval
}

results = evaluate_by_language(model, eval_sets)
```

### Q56: What is continued pre-training vs fine-tuning?
**A:** Key differences:
- **Continued Pre-training (CPT)**:
  - Train on unlabeled domain text (raw documents)
  - Uses causal language modeling objective
  - Adapts model to domain vocabulary and style
  - Example: Feed medical papers to learn medical terminology
  - Typically 1 epoch on large corpus
  - Lower learning rate (1e-5 to 5e-5)

- **Fine-tuning**:
  - Train on labeled task data (instruction-response pairs)
  - Uses supervised learning objective
  - Teaches specific task behaviors
  - Example: Medical Q&A pairs to answer questions
  - Multiple epochs (3-5) on smaller dataset
  - Higher learning rate (2e-5 to 2e-4)

**Recommended workflow**:
1. Base model → 2. Continued pre-training (domain adaptation) → 3. Fine-tuning (task-specific)

```python
# Stage 1: Continued Pre-training
cpt_dataset = load_dataset("text", data_files="medical_papers.txt")

cpt_trainer = Trainer(
    model=model,
    train_dataset=cpt_dataset,
    data_collator=DataCollatorForLanguageModeling(tokenizer, mlm=False),
    args=TrainingArguments(
        num_train_epochs=1,
        learning_rate=1e-5,
        per_device_train_batch_size=4,
    )
)
cpt_trainer.train()

# Stage 2: Instruction Fine-tuning
sft_dataset = load_dataset("medical_qa_pairs")

sft_trainer = SFTTrainer(
    model=model,
    train_dataset=sft_dataset,
    args=TrainingArguments(
        num_train_epochs=3,
        learning_rate=2e-5,
    )
)
sft_trainer.train()
```

### Q57: How do I implement few-shot fine-tuning with very limited data?
**A:** Strategies for few-shot scenarios (10-1000 examples):
```python
# 1. Data augmentation is critical
from nlpaug.augmenter.word import SynonymAug, BackTranslationAug

aug_synonym = SynonymAug(aug_src='wordnet')
aug_backtrans = BackTranslationAug(
    from_model_name='facebook/wmt19-en-de',
    to_model_name='facebook/wmt19-de-en'
)

def augment_example(text, n_aug=5):
    augmented = [text]  # Include original
    for _ in range(n_aug):
        augmented.append(aug_synonym.augment(text))
        augmented.append(aug_backtrans.augment(text))
    return augmented

# 2. Use smaller LoRA rank to prevent overfitting
lora_config = LoraConfig(
    r=4,  # Smaller rank for few-shot
    lora_alpha=8,
    lora_dropout=0.1,  # Higher dropout
    target_modules=["q_proj", "v_proj"]  # Fewer modules
)

# 3. Stronger regularization
training_args = TrainingArguments(
    num_train_epochs=10,  # More epochs for few-shot
    learning_rate=1e-4,
    weight_decay=0.1,  # Higher weight decay
    warmup_ratio=0.2,  # Longer warmup
    eval_steps=10,  # Frequent evaluation
    load_best_model_at_end=True,
    metric_for_best_model="eval_loss",
)

# 4. Leverage pre-trained task vectors
# Start from a model already fine-tuned on similar task
base_model = "meta-llama/Llama-2-7b-chat-hf"  # Already instruction-tuned

# 5. Few-shot prompting in training data
def create_few_shot_examples(examples, n_shots=3):
    formatted = []
    for i, example in enumerate(examples):
        # Include few-shot context
        shots = examples[max(0, i-n_shots):i]
        shot_text = "\n\n".join([
            f"Example: {s['input']}\nOutput: {s['output']}"
            for s in shots
        ])

        formatted.append({
            "text": f"{shot_text}\n\nExample: {example['input']}\nOutput: {example['output']}"
        })

    return formatted

# 6. Mix with general instruction data
general_data = load_dataset("tatsu-lab/alpaca", split="train").shuffle(seed=42).select(range(1000))
specific_data = your_few_shot_data

mixed = concatenate_datasets([general_data, specific_data])
```

### Q58: What is the best way to version control fine-tuned models?
**A:** Model versioning best practices:
```python
# 1. Use Hugging Face Hub for model versioning
from huggingface_hub import HfApi, create_repo

api = HfApi()

# Create repository
repo_id = "username/model-name"
create_repo(repo_id, repo_type="model", private=False)

# 2. Tag different versions
model.push_to_hub(
    repo_id,
    commit_message="v1.0: Initial fine-tuned model",
    tags=["fine-tuning", "llama2", "medical"]
)

# Later versions
model_v2.push_to_hub(
    repo_id,
    commit_message="v1.1: Improved with additional data",
    create_pr=False  # Or True for review
)

# 3. Track training configurations with MLflow
import mlflow

mlflow.set_experiment("llama2-medical-finetuning")

with mlflow.start_run(run_name="experiment-001"):
    # Log parameters
    mlflow.log_params({
        "model": "meta-llama/Llama-2-7b-hf",
        "lora_r": 16,
        "lora_alpha": 32,
        "learning_rate": 2e-4,
        "batch_size": 8,
        "epochs": 3,
    })

    # Train model
    trainer.train()

    # Log metrics
    mlflow.log_metrics({
        "final_loss": trainer.state.log_history[-1]["loss"],
        "eval_loss": eval_result["eval_loss"],
    })

    # Log model
    mlflow.transformers.log_model(
        transformers_model=model,
        artifact_path="model",
    )

# 4. Git-based model versioning with DVC
"""
# Install DVC
pip install dvc dvc-s3

# Initialize DVC
dvc init

# Track model files
dvc add models/llama2-finetuned/
git add models/llama2-finetuned/.dvc
git commit -m "Add model v1.0"
git tag v1.0

# Push to remote storage
dvc remote add -d myremote s3://mybucket/models
dvc push
"""

# 5. Document model cards
from huggingface_hub import ModelCard

content = """
---
language: en
license: llama2
tags:
- medical
- fine-tuning
datasets:
- medical-qa-dataset
metrics:
- accuracy
---

# Llama 2 Medical QA Model

## Model Description
Fine-tuned Llama 2 7B for medical question answering.

## Training Data
- Dataset: Medical QA pairs
- Size: 50,000 examples
- Source: [link]

## Training Procedure
- Base model: meta-llama/Llama-2-7b-hf
- Method: QLoRA (r=16)
- Learning rate: 2e-4
- Epochs: 3
- Hardware: 1x A100 40GB

## Evaluation Results
- Accuracy: 87.5%
- Perplexity: 12.3

## Limitations
- May produce medically inaccurate information
- Not a substitute for professional medical advice
- Trained only on English data

## Version History
- v1.0 (2024-01-15): Initial release
- v1.1 (2024-02-01): Improved with additional training data
"""

card = ModelCard(content)
card.push_to_hub(repo_id)
```

### Q59: How do I handle long document fine-tuning when documents exceed context length?
**A:** Strategies for long documents:
```python
# 1. Sliding window approach
def create_sliding_windows(text, window_size=2048, stride=1024):
    tokens = tokenizer(text, return_tensors="pt", add_special_tokens=False)
    input_ids = tokens["input_ids"][0]

    windows = []
    for i in range(0, len(input_ids) - window_size + 1, stride):
        window = input_ids[i:i + window_size]
        windows.append(window)

    return windows

# 2. Hierarchical processing
class HierarchicalModel:
    def __init__(self, chunk_model, aggregation_model):
        self.chunk_model = chunk_model  # Process chunks
        self.aggregation_model = aggregation_model  # Combine chunks

    def process_long_document(self, document, chunk_size=512):
        chunks = split_document(document, chunk_size)

        # Encode each chunk
        chunk_embeddings = []
        for chunk in chunks:
            embedding = self.chunk_model.encode(chunk)
            chunk_embeddings.append(embedding)

        # Aggregate chunk information
        document_representation = self.aggregation_model(chunk_embeddings)

        return document_representation

# 3. Recurrent processing with memory
from transformers import LongformerModel, LEDForConditionalGeneration

# Use models designed for long context
longformer = LongformerModel.from_pretrained("allenai/longformer-base-4096")
# Supports up to 4096 tokens

led = LEDForConditionalGeneration.from_pretrained("allenai/led-base-16384")
# Supports up to 16,384 tokens

# 4. Summarize then fine-tune approach
def prepare_long_doc_dataset(documents):
    processed = []

    for doc in documents:
        if len(tokenizer(doc["text"])["input_ids"]) > 2048:
            # Summarize long documents first
            summary = summarizer(doc["text"], max_length=512)
            processed.append({
                "text": summary,
                "label": doc["label"]
            })
        else:
            processed.append(doc)

    return processed

# 5. Chunk-based training with loss aggregation
class ChunkedTrainer(Trainer):
    def compute_loss(self, model, inputs, return_outputs=False):
        # Split input into chunks
        chunks = self.split_into_chunks(inputs, chunk_size=512)

        total_loss = 0
        for chunk in chunks:
            outputs = model(**chunk)
            total_loss += outputs.loss

        # Average loss across chunks
        loss = total_loss / len(chunks)

        return (loss, outputs) if return_outputs else loss

# 6. Position interpolation for context extension
from transformers import LlamaConfig

config = LlamaConfig.from_pretrained("meta-llama/Llama-2-7b-hf")
config.rope_scaling = {
    "type": "linear",
    "factor": 4.0  # Extend 2k → 8k context
}

model = LlamaForCausalLM.from_pretrained(
    "meta-llama/Llama-2-7b-hf",
    config=config
)
```

### Q60: What is instruction tuning dataset quality and how do I measure it?
**A:** Dataset quality metrics and improvement:
```python
# 1. Diversity metrics
from sentence_transformers import SentenceTransformer
from sklearn.metrics.pairwise import cosine_similarity
import numpy as np

def measure_diversity(dataset):
    model = SentenceTransformer('all-MiniLM-L6-v2')

    # Get embeddings
    texts = [ex["instruction"] for ex in dataset]
    embeddings = model.encode(texts)

    # Calculate pairwise similarities
    similarities = cosine_similarity(embeddings)

    # Diversity score (lower similarity = higher diversity)
    avg_similarity = (similarities.sum() - len(similarities)) / (len(similarities) ** 2 - len(similarities))
    diversity_score = 1 - avg_similarity

    print(f"Diversity Score: {diversity_score:.3f}")  # Higher is better

    # Find duplicates/near-duplicates
    threshold = 0.95
    duplicates = []
    for i in range(len(similarities)):
        for j in range(i+1, len(similarities)):
            if similarities[i][j] > threshold:
                duplicates.append((i, j, similarities[i][j]))

    print(f"Near-duplicates found: {len(duplicates)}")
    return diversity_score, duplicates

# 2. Response quality scoring
from openai import OpenAI

client = OpenAI()

def score_response_quality(instruction, response):
    prompt = f"""Rate the quality of this response on a scale of 1-10:

Instruction: {instruction}
Response: {response}

Consider:
- Correctness
- Completeness
- Clarity
- Relevance

Score (1-10):"""

    result = client.chat.completions.create(
        model="gpt-4",
        messages=[{"role": "user", "content": prompt}],
        temperature=0.1
    )

    score = int(result.choices[0].message.content.strip())
    return score

# 3. Length distribution analysis
def analyze_length_distribution(dataset):
    lengths = [len(tokenizer(ex["response"])["input_ids"]) for ex in dataset]

    stats = {
        "mean": np.mean(lengths),
        "median": np.median(lengths),
        "std": np.std(lengths),
        "min": np.min(lengths),
        "max": np.max(lengths),
        "percentile_25": np.percentile(lengths, 25),
        "percentile_75": np.percentile(lengths, 75),
    }

    # Flag issues
    if stats["std"] > stats["mean"]:
        print("⚠️ High variance in response lengths")
    if stats["max"] > 2048:
        print("⚠️ Some responses exceed typical context length")

    return stats

# 4. Task distribution analysis
from collections import Counter

def analyze_task_distribution(dataset):
    # Classify tasks
    task_classifier = pipeline("zero-shot-classification",
                              model="facebook/bart-large-mnli")

    task_labels = [
        "question answering",
        "summarization",
        "translation",
        "code generation",
        "creative writing",
        "analysis",
        "classification"
    ]

    tasks = []
    for example in dataset:
        result = task_classifier(
            example["instruction"],
            candidate_labels=task_labels
        )
        tasks.append(result["labels"][0])

    distribution = Counter(tasks)

    # Check for balance
    total = len(tasks)
    for task, count in distribution.items():
        percentage = (count / total) * 100
        print(f"{task}: {count} ({percentage:.1f}%)")

    return distribution

# 5. Automated quality filtering
def filter_low_quality_examples(dataset):
    filtered = []

    for example in dataset:
        # Quality checks
        checks = [
            len(example["response"]) > 10,  # Not too short
            len(example["response"]) < 2048,  # Not too long
            not has_repetition(example["response"]),  # No repetitive text
            is_coherent(example["response"]),  # Coherent
            not contains_placeholders(example["response"]),  # No [TODO], etc.
        ]

        if all(checks):
            filtered.append(example)
        else:
            print(f"Filtered: {example['instruction'][:50]}...")

    print(f"Kept {len(filtered)}/{len(dataset)} examples ({len(filtered)/len(dataset)*100:.1f}%)")
    return filtered

def has_repetition(text, threshold=0.3):
    """Check for repetitive n-grams"""
    words = text.split()
    trigrams = [tuple(words[i:i+3]) for i in range(len(words)-2)]
    unique_ratio = len(set(trigrams)) / len(trigrams) if trigrams else 1
    return unique_ratio < (1 - threshold)

def contains_placeholders(text):
    """Check for placeholder text"""
    placeholders = ["[TODO]", "[INSERT]", "[...]", "TODO:", "FIXME:"]
    return any(p in text for p in placeholders)
```

### Q61: How do I implement retrieval-augmented fine-tuning (RAFT)?
**A:** Combining retrieval with fine-tuning:
```python
from sentence_transformers import SentenceTransformer
import faiss
import numpy as np

# 1. Build retrieval index
class RetrievalAugmentedDataset:
    def __init__(self, documents, model_name='all-MiniLM-L6-v2'):
        self.documents = documents
        self.encoder = SentenceTransformer(model_name)

        # Create FAISS index
        self.embeddings = self.encoder.encode([doc["text"] for doc in documents])
        self.index = faiss.IndexFlatL2(self.embeddings.shape[1])
        self.index.add(self.embeddings.astype('float32'))

    def retrieve(self, query, k=3):
        query_embedding = self.encoder.encode([query])
        distances, indices = self.index.search(query_embedding.astype('float32'), k)

        retrieved_docs = [self.documents[idx] for idx in indices[0]]
        return retrieved_docs

# 2. Augment training examples with retrieved context
def create_raft_examples(dataset, retriever):
    augmented = []

    for example in dataset:
        # Retrieve relevant documents
        retrieved = retriever.retrieve(example["instruction"], k=3)

        # Format with context
        context = "\n\n".join([doc["text"] for doc in retrieved])

        augmented_text = f"""Context:
{context}

Question: {example["instruction"]}

Answer: {example["response"]}"""

        augmented.append({"text": augmented_text})

    return augmented

# 3. Train model with retrieval-augmented examples
retriever = RetrievalAugmentedDataset(knowledge_base)
raft_dataset = create_raft_examples(training_data, retriever)

trainer = SFTTrainer(
    model=model,
    train_dataset=raft_dataset,
    args=training_args,
)

trainer.train()

# 4. Inference with retrieval
def generate_with_retrieval(model, tokenizer, query, retriever):
    # Retrieve relevant context
    retrieved_docs = retriever.retrieve(query, k=3)
    context = "\n\n".join([doc["text"] for doc in retrieved_docs])

    # Format prompt
    prompt = f"""Context:
{context}

Question: {query}

Answer:"""

    # Generate
    inputs = tokenizer(prompt, return_tensors="pt").to(model.device)
    outputs = model.generate(
        **inputs,
        max_new_tokens=256,
        temperature=0.7,
    )

    response = tokenizer.decode(outputs[0], skip_special_tokens=True)
    return response

# 5. Hybrid approach: Retrieval + Fine-tuned model
class RAFTModel:
    def __init__(self, base_model, retriever):
        self.model = base_model
        self.retriever = retriever

    def __call__(self, query):
        # Always retrieve context at inference
        return generate_with_retrieval(
            self.model,
            tokenizer,
            query,
            self.retriever
        )

raft_model = RAFTModel(fine_tuned_model, retriever)
response = raft_model("What is quantum computing?")
```

**Benefits**: Combines parametric knowledge (model weights) with non-parametric knowledge (retrieved documents)

### Q62: What are the different types of attention mechanisms in fine-tuning?
**A:** Attention variants for efficient fine-tuning:
```python
# 1. Flash Attention 2 (fastest, most memory efficient)
from transformers import AutoModelForCausalLM

model = AutoModelForCausalLM.from_pretrained(
    "meta-llama/Llama-2-7b-hf",
    use_flash_attention_2=True,  # 2-4x faster, 50% less memory
    torch_dtype=torch.bfloat16,
)

# 2. Grouped Query Attention (GQA)
# Used in Llama 2, Mistral - more efficient than standard attention
# Fewer key-value heads than query heads
# No configuration needed, built into model architecture

# 3. Multi-Query Attention (MQA)
# Single KV head shared across all query heads
# Faster inference, slightly lower quality
# Used in: Falcon, StarCoder

# 4. Sliding Window Attention
# Only attends to local context window
# Used in: Mistral (window size 4096)
# Benefits: Constant memory, faster for long sequences

from transformers import MistralConfig

config = MistralConfig.from_pretrained("mistralai/Mistral-7B-v0.1")
print(f"Sliding window size: {config.sliding_window}")  # 4096

# 5. Sparse Attention patterns
from transformers import LongformerModel

# Longformer uses combination of:
# - Local attention (sliding window)
# - Global attention (selected tokens)
model = LongformerModel.from_pretrained("allenai/longformer-base-4096")

# Custom attention mask for global attention
attention_mask = torch.ones(input_ids.shape)
global_attention_mask = torch.zeros(input_ids.shape)
global_attention_mask[:, 0] = 1  # First token gets global attention

outputs = model(
    input_ids,
    attention_mask=attention_mask,
    global_attention_mask=global_attention_mask
)

# 6. Performance comparison
"""
Attention Type    | Speed  | Memory | Quality | Use Case
------------------|--------|--------|---------|------------------
Standard          | 1x     | 1x     | 100%    | Baseline
Flash Attention 2 | 3x     | 0.5x   | 100%    | Always use if available
GQA              | 1.3x   | 0.8x   | 98%     | Good default (Llama 2)
MQA              | 1.5x   | 0.6x   | 95%     | Fast inference priority
Sliding Window   | 1.2x   | 0.7x   | 97%     | Long sequences (Mistral)
Sparse (Longformer)| 0.8x  | 0.4x   | 94%     | Very long docs (16k+)
"""
```

**Recommendation**: Always use Flash Attention 2 when available

### Q63: How do I fine-tune for better factual accuracy and reduce hallucinations?
**A:** Techniques to improve factuality:
```python
# 1. Use grounded instruction data
def create_grounded_examples(facts_database):
    examples = []

    for fact in facts_database:
        example = {
            "instruction": f"What is {fact['topic']}?",
            "context": fact["source_text"],  # Include source
            "response": f"Based on the context: {fact['answer']}"
        }
        examples.append(example)

    return examples

# 2. Add fact-checking training signal
class FactCheckingLoss(torch.nn.Module):
    def __init__(self, fact_checker, weight=0.3):
        super().__init__()
        self.fact_checker = fact_checker
        self.weight = weight

    def forward(self, generated_text, ground_truth):
        # Standard generation loss
        gen_loss = F.cross_entropy(generated_text, ground_truth)

        # Fact checking loss
        is_factual = self.fact_checker.verify(generated_text)
        fact_loss = 0 if is_factual else 1.0

        return gen_loss + self.weight * fact_loss

# 3. Training with attribution
attribution_examples = [
    {
        "instruction": "When was the Eiffel Tower built?",
        "response": "The Eiffel Tower was built in 1889. [Source: Historical records]"
    },
    {
        "instruction": "What is the capital of France?",
        "response": "The capital of France is Paris. [Source: Geography database]"
    }
]

# 4. Uncertainty quantification
def train_with_uncertainty():
    # Teach model to say "I don't know" when uncertain
    uncertainty_examples = [
        {
            "instruction": "What is the population of Mars?",
            "response": "I don't have reliable information about the current population of Mars as it is not permanently inhabited."
        },
        {
            "instruction": "Who will win the 2025 World Cup?",
            "response": "I cannot predict future events. The 2025 World Cup has not occurred yet."
        }
    ]

    return uncertainty_examples

# 5. Fact verification during training
from transformers import pipeline

fact_checker = pipeline("text-classification",
                       model="microsoft/deberta-v3-base-tasksource-nli")

def verify_training_data(dataset):
    verified = []

    for example in dataset:
        # Check if response is supported by instruction/context
        premise = example.get("context", example["instruction"])
        hypothesis = example["response"]

        result = fact_checker({
            "text": premise,
            "text_pair": hypothesis
        })

        if result[0]["label"] == "entailment" or result[0]["score"] > 0.7:
            verified.append(example)
        else:
            print(f"⚠️ Potential hallucination filtered: {example['instruction'][:50]}")

    return verified

# 6. Constrained decoding for factual generation
class FactualConstraintDecoder:
    def __init__(self, knowledge_base):
        self.kb = knowledge_base

    def decode(self, model, prompt, **kwargs):
        # Generate with constraints
        outputs = model.generate(
            prompt,
            num_beams=5,
            num_return_sequences=5,
            **kwargs
        )

        # Rerank by factuality
        candidates = [tokenizer.decode(out) for out in outputs]
        scores = [self.fact_check_score(c) for c in candidates]

        best_idx = np.argmax(scores)
        return candidates[best_idx]

    def fact_check_score(self, text):
        # Score based on KB overlap
        score = 0
        for fact in self.kb:
            if fact in text:
                score += 1
        return score

# 7. Post-training fact alignment
# Use DPO with factual preferences
factual_preferences = [
    {
        "prompt": "What is the speed of light?",
        "chosen": "The speed of light in vacuum is approximately 299,792,458 meters per second.",
        "rejected": "The speed of light is very fast, around 300,000 km/s I think."
    }
]

from trl import DPOTrainer

dpo_trainer = DPOTrainer(
    model=model,
    train_dataset=factual_preferences,
    args=dpo_config,
)

dpo_trainer.train()
```

### Q64: What is model merging and when should I use it?
**A:** Combining multiple fine-tuned models:
```python
# 1. Simple weight averaging (Model Soup)
from transformers import AutoModelForCausalLM
import torch

def average_models(model_paths, weights=None):
    if weights is None:
        weights = [1.0 / len(model_paths)] * len(model_paths)

    # Load first model as base
    merged_model = AutoModelForCausalLM.from_pretrained(model_paths[0])
    merged_state = merged_model.state_dict()

    # Initialize with zeros
    for key in merged_state:
        merged_state[key] = torch.zeros_like(merged_state[key])

    # Weighted average
    for model_path, weight in zip(model_paths, weights):
        model = AutoModelForCausalLM.from_pretrained(model_path)
        state = model.state_dict()

        for key in merged_state:
            merged_state[key] += weight * state[key]

    merged_model.load_state_dict(merged_state)
    return merged_model

# Usage
models = [
    "./model_finetuned_on_math",
    "./model_finetuned_on_code",
    "./model_finetuned_on_writing"
]

merged = average_models(models, weights=[0.4, 0.4, 0.2])

# 2. SLERP merging (Spherical Linear Interpolation)
def slerp_merge(model1, model2, t=0.5):
    """
    Smoother interpolation than linear averaging
    t=0: full model1, t=1: full model2
    """
    state1 = model1.state_dict()
    state2 = model2.state_dict()
    merged_state = {}

    for key in state1:
        w1 = state1[key]
        w2 = state2[key]

        # Normalize
        w1_norm = w1 / (torch.norm(w1) + 1e-8)
        w2_norm = w2 / (torch.norm(w2) + 1e-8)

        # Compute angle
        dot = torch.sum(w1_norm * w2_norm)
        omega = torch.acos(torch.clamp(dot, -1, 1))

        # SLERP
        if omega.abs() < 1e-6:
            merged_state[key] = (1 - t) * w1 + t * w2
        else:
            merged_state[key] = (torch.sin((1-t)*omega)/torch.sin(omega))*w1 + \
                               (torch.sin(t*omega)/torch.sin(omega))*w2

    merged_model = copy.deepcopy(model1)
    merged_model.load_state_dict(merged_state)
    return merged_model

# 3. Task Arithmetic (adding and subtracting task vectors)
def task_arithmetic(base_model, finetuned_model, scaling=1.0):
    """
    task_vector = finetuned - base
    new_model = base + scaling * task_vector
    """
    base_state = base_model.state_dict()
    ft_state = finetuned_model.state_dict()

    new_state = {}
    for key in base_state:
        task_vector = ft_state[key] - base_state[key]
        new_state[key] = base_state[key] + scaling * task_vector

    new_model = copy.deepcopy(base_model)
    new_model.load_state_dict(new_state)
    return new_model

# Combine multiple task vectors
def combine_tasks(base_model, task_models, scalings):
    base_state = base_model.state_dict()
    combined_state = {k: v.clone() for k, v in base_state.items()}

    for task_model, scaling in zip(task_models, scalings):
        task_state = task_model.state_dict()
        for key in base_state:
            task_vector = task_state[key] - base_state[key]
            combined_state[key] += scaling * task_vector

    combined_model = copy.deepcopy(base_model)
    combined_model.load_state_dict(combined_state)
    return combined_model

# 4. DARE merging (Drop And REscale)
def dare_merge(models, drop_rate=0.9):
    """
    Randomly drop parameters from each model, merge, then rescale
    Reduces interference between models
    """
    import random

    merged_state = {}
    base_state = models[0].state_dict()

    for key in base_state:
        # Random mask for each model
        masks = [torch.rand_like(base_state[key]) > drop_rate for _ in models]

        # Merge with masks
        merged = torch.zeros_like(base_state[key])
        total_weight = 0

        for model, mask in zip(models, masks):
            state = model.state_dict()
            merged += mask.float() * state[key]
            total_weight += mask.float()

        # Rescale
        merged_state[key] = merged / (total_weight + 1e-8)

    merged_model = copy.deepcopy(models[0])
    merged_model.load_state_dict(merged_state)
    return merged_model

# 5. When to use each method
"""
Method            | Use Case
------------------|------------------------------------------
Simple Average    | Similar tasks, quick merge
SLERP             | Smoother interpolation, similar tasks
Task Arithmetic   | Combining/removing specific capabilities
DARE              | Many models, reduce interference
Model Soup        | Multiple checkpoints from same run
"""

# 6. Practical example: Merge specialized models
base = AutoModelForCausalLM.from_pretrained("meta-llama/Llama-2-7b-hf")
math_model = AutoModelForCausalLM.from_pretrained("./llama-math")
code_model = AutoModelForCausalLM.from_pretrained("./llama-code")

# Create multi-talented model
multi_task = combine_tasks(
    base,
    [math_model, code_model],
    scalings=[0.5, 0.5]  # Equal contribution
)
```

**When to merge**: When you have multiple task-specific models and want a single model that can handle all tasks

### Q65: How do I implement online learning for continuous fine-tuning?
**A:** Continuous learning strategies:
```python
from collections import deque
import torch

# 1. Experience Replay Buffer
class ReplayBuffer:
    def __init__(self, capacity=10000):
        self.buffer = deque(maxlen=capacity)

    def add(self, example):
        self.buffer.append(example)

    def sample(self, batch_size):
        indices = np.random.choice(len(self.buffer), batch_size, replace=False)
        return [self.buffer[i] for i in indices]

    def __len__(self):
        return len(self.buffer)

# 2. Online fine-tuning loop
class OnlineFineTuner:
    def __init__(self, model, tokenizer, replay_capacity=10000):
        self.model = model
        self.tokenizer = tokenizer
        self.replay_buffer = ReplayBuffer(replay_capacity)
        self.optimizer = torch.optim.AdamW(model.parameters(), lr=1e-5)

    def update(self, new_examples, replay_ratio=0.5):
        """
        new_examples: fresh data from production
        replay_ratio: proportion of batch from replay buffer
        """
        # Add to replay buffer
        for example in new_examples:
            self.replay_buffer.add(example)

        # Create mixed batch
        batch_size = len(new_examples)
        num_replay = int(batch_size * replay_ratio)
        num_new = batch_size - num_replay

        batch = new_examples[:num_new]
        if len(self.replay_buffer) >= num_replay:
            batch += self.replay_buffer.sample(num_replay)

        # Train step
        self.model.train()
        self.optimizer.zero_grad()

        inputs = self.tokenizer(
            [ex["text"] for ex in batch],
            return_tensors="pt",
            padding=True,
            truncation=True
        ).to(self.model.device)

        outputs = self.model(**inputs, labels=inputs["input_ids"])
        loss = outputs.loss

        loss.backward()
        self.optimizer.step()

        return loss.item()

# 3. Elastic Weight Consolidation (EWC) for continual learning
class EWCFineTuner:
    def __init__(self, model, importance=1000):
        self.model = model
        self.importance = importance
        self.fisher_info = {}
        self.optimal_params = {}

    def compute_fisher_information(self, dataset):
        """Compute Fisher Information Matrix on previous task"""
        self.model.eval()
        self.fisher_info = {n: torch.zeros_like(p) for n, p in self.model.named_parameters()}

        for example in dataset:
            self.model.zero_grad()
            inputs = self.tokenizer(example["text"], return_tensors="pt")
            outputs = self.model(**inputs, labels=inputs["input_ids"])
            loss = outputs.loss
            loss.backward()

            for n, p in self.model.named_parameters():
                if p.grad is not None:
                    self.fisher_info[n] += p.grad.pow(2) / len(dataset)

        # Save optimal parameters
        self.optimal_params = {n: p.clone().detach() for n, p in self.model.named_parameters()}

    def ewc_loss(self):
        """Compute EWC regularization loss"""
        loss = 0
        for n, p in self.model.named_parameters():
            if n in self.fisher_info:
                loss += (self.fisher_info[n] * (p - self.optimal_params[n]).pow(2)).sum()
        return self.importance * loss

    def train_step(self, batch):
        # Regular loss
        outputs = self.model(**batch, labels=batch["input_ids"])
        task_loss = outputs.loss

        # EWC regularization
        ewc_reg = self.ewc_loss()

        total_loss = task_loss + ewc_reg
        return total_loss

# 4. Progressive model updates
class ProgressiveUpdater:
    def __init__(self, model, update_frequency=100):
        self.model = model
        self.update_frequency = update_frequency
        self.examples_seen = 0
        self.buffer = []

    def add_example(self, example):
        self.buffer.append(example)
        self.examples_seen += 1

        # Trigger update
        if self.examples_seen % self.update_frequency == 0:
            self.perform_update()
            self.buffer = []

    def perform_update(self):
        print(f"Performing incremental update with {len(self.buffer)} examples")

        trainer = Trainer(
            model=self.model,
            train_dataset=Dataset.from_list(self.buffer),
            args=TrainingArguments(
                output_dir="./tmp",
                num_train_epochs=1,
                per_device_train_batch_size=4,
                learning_rate=5e-6,  # Lower LR for stability
            )
        )

        trainer.train()

# 5. Deployment pattern
def deploy_online_learning_system():
    """
    Production setup for continuous learning
    """
    model = AutoModelForCausalLM.from_pretrained("./base-model")
    tokenizer = AutoTokenizer.from_pretrained("./base-model")

    online_tuner = OnlineFineTuner(model, tokenizer)

    # Simulate production stream
    while True:
        # Get new examples from production (user feedback, corrections, etc.)
        new_examples = fetch_new_production_data()

        if len(new_examples) > 0:
            # Filter quality
            new_examples = quality_filter(new_examples)

            # Update model
            loss = online_tuner.update(new_examples, replay_ratio=0.5)
            print(f"Updated model, loss: {loss:.4f}")

            # Periodic checkpoint
            if should_checkpoint():
                model.save_pretrained(f"./checkpoints/model_{timestamp}")
                evaluate_model(model)

# 6. Monitoring and rollback
class ModelVersionManager:
    def __init__(self):
        self.versions = []
        self.performance_history = []

    def save_checkpoint(self, model, metrics):
        version_id = len(self.versions)
        checkpoint_path = f"./versions/v{version_id}"
        model.save_pretrained(checkpoint_path)

        self.versions.append(checkpoint_path)
        self.performance_history.append(metrics)

    def should_rollback(self, current_metrics):
        if len(self.performance_history) == 0:
            return False

        # Rollback if performance drops significantly
        best_past = max(self.performance_history, key=lambda x: x["accuracy"])

        if current_metrics["accuracy"] < best_past["accuracy"] * 0.95:
            return True

        return False

    def rollback_to_best(self):
        best_idx = np.argmax([m["accuracy"] for m in self.performance_history])
        best_model_path = self.versions[best_idx]
        print(f"Rolling back to version {best_idx}")
        return AutoModelForCausalLM.from_pretrained(best_model_path)
```

### Q66: What is the difference between chat templates and how do I format them correctly?
**A:** Chat format specifications:
```python
# 1. Llama 2 Chat Format
def format_llama2_chat(messages):
    B_INST, E_INST = "[INST]", "[/INST]"
    B_SYS, E_SYS = "<<SYS>>\n", "\n<</SYS>>\n\n"
    BOS, EOS = "<s>", "</s>"

    if messages[0]["role"] == "system":
        system = messages[0]["content"]
        messages = messages[1:]
    else:
        system = "You are a helpful assistant."

    formatted = f"{BOS}{B_INST} {B_SYS}{system}{E_SYS}"

    for i, msg in enumerate(messages):
        if msg["role"] == "user":
            formatted += f"{msg['content']} {E_INST} "
        elif msg["role"] == "assistant":
            formatted += f"{msg['content']} {EOS}"
            if i < len(messages) - 1:
                formatted += f"{BOS}{B_INST} "

    return formatted

# Example
messages = [
    {"role": "system", "content": "You are a helpful assistant."},
    {"role": "user", "content": "What is AI?"},
    {"role": "assistant", "content": "AI stands for Artificial Intelligence."},
    {"role": "user", "content": "Tell me more."}
]

llama2_text = format_llama2_chat(messages)
# <s>[INST] <<SYS>>\nYou are a helpful assistant.\n<</SYS>>\n\nWhat is AI? [/INST] AI stands for Artificial Intelligence. </s><s>[INST] Tell me more. [/INST]

# 2. ChatML Format (OpenAI, Mistral)
def format_chatml(messages):
    formatted = ""
    for msg in messages:
        formatted += f"<|im_start|>{msg['role']}\n{msg['content']}<|im_end|>\n"
    formatted += "<|im_start|>assistant\n"
    return formatted

chatml_text = format_chatml(messages)
# <|im_start|>system
# You are a helpful assistant.<|im_end|>
# <|im_start|>user
# What is AI?<|im_end|>
# <|im_start|>assistant
# AI stands for Artificial Intelligence.<|im_end|>
# <|im_start|>user
# Tell me more.<|im_end|>
# <|im_start|>assistant

# 3. Alpaca Format (Simple instruction following)
def format_alpaca(instruction, input_text="", output=""):
    if input_text:
        prompt = f"""Below is an instruction that describes a task, paired with an input that provides further context. Write a response that appropriately completes the request.

### Instruction:
{instruction}

### Input:
{input_text}

### Response:
{output}"""
    else:
        prompt = f"""Below is an instruction that describes a task. Write a response that appropriately completes the request.

### Instruction:
{instruction}

### Response:
{output}"""

    return prompt

# 4. Vicuna/ShareGPT Format
def format_vicuna(messages):
    formatted = ""
    for msg in messages:
        if msg["role"] == "system":
            formatted += f"{msg['content']}\n\n"
        elif msg["role"] == "user":
            formatted += f"USER: {msg['content']}\n"
        elif msg["role"] == "assistant":
            formatted += f"ASSISTANT: {msg['content']}\n"

    if messages[-1]["role"] != "assistant":
        formatted += "ASSISTANT: "

    return formatted

# 5. Using Hugging Face's chat templates
from transformers import AutoTokenizer

# Most modern models have built-in chat templates
tokenizer = AutoTokenizer.from_pretrained("mistralai/Mistral-7B-Instruct-v0.2")

# Apply chat template automatically
formatted = tokenizer.apply_chat_template(
    messages,
    tokenize=False,
    add_generation_prompt=True
)

print(formatted)

# 6. Training with chat templates
def prepare_chat_dataset(dataset, template_type="llama2"):
    formatted_data = []

    for conversation in dataset:
        if template_type == "llama2":
            text = format_llama2_chat(conversation["messages"])
        elif template_type == "chatml":
            text = format_chatml(conversation["messages"])
        elif template_type == "vicuna":
            text = format_vicuna(conversation["messages"])

        formatted_data.append({"text": text})

    return Dataset.from_list(formatted_data)

# 7. Model-specific template detection
MODEL_TEMPLATES = {
    "llama-2-chat": "llama2",
    "mistral-instruct": "chatml",
    "vicuna": "vicuna",
    "alpaca": "alpaca",
    "openchat": "chatml",
}

def auto_detect_template(model_name):
    for key, template in MODEL_TEMPLATES.items():
        if key in model_name.lower():
            return template
    return "chatml"  # Default

# 8. Custom template training
def create_custom_template():
    template = """<|start|>system
{system}<|end|>
<|start|>user
{user}<|end|>
<|start|>assistant
{assistant}<|end|>"""

    # Define special tokens
    special_tokens = {
        "additional_special_tokens": ["<|start|>", "<|end|>"]
    }

    tokenizer.add_special_tokens(special_tokens)
    model.resize_token_embeddings(len(tokenizer))

    return template
```

**Key takeaway**: Always use the chat format that matches your base model's training

### Q67: How do I handle numerical and mathematical reasoning in fine-tuning?
**A:** Improving mathematical capabilities:
```python
# 1. Chain-of-Thought (CoT) training data
cot_examples = [
    {
        "instruction": "Solve: If a train travels 120 km in 2 hours, what is its average speed?",
        "response": """Let me solve this step by step:

Step 1: Identify the given information
- Distance = 120 km
- Time = 2 hours

Step 2: Recall the formula
Speed = Distance / Time

Step 3: Calculate
Speed = 120 km / 2 hours
Speed = 60 km/hour

Answer: The train's average speed is 60 km/hour."""
    },
    {
        "instruction": "What is 15% of 80?",
        "response": """Let me calculate this step by step:

Step 1: Convert percentage to decimal
15% = 15/100 = 0.15

Step 2: Multiply by the number
0.15 × 80 = 12

Answer: 15% of 80 is 12."""
    }
]

# 2. Tool use for calculations
def format_with_calculator_tool():
    example = {
        "instruction": "Calculate (25 * 4) + (100 / 5)",
        "response": """I'll use the calculator to solve this:

Step 1: Calculate 25 * 4
<calculator>25 * 4</calculator>
Result: 100

Step 2: Calculate 100 / 5
<calculator>100 / 5</calculator>
Result: 20

Step 3: Add the results
<calculator>100 + 20</calculator>
Result: 120

Final answer: 120"""
    }
    return example

# 3. Program-aided Language Model (PAL)
pal_examples = [
    {
        "instruction": "A rectangle has length 15 cm and width 8 cm. What is its area?",
        "response": """I'll write a Python program to solve this:

```python
# Given
length = 15  # cm
width = 8    # cm

# Calculate area
area = length * width

print(f"The area is {area} square cm")
```

Output: The area is 120 square cm

Answer: The area of the rectangle is 120 square cm."""
    }
]

# 4. Mix mathematical datasets
from datasets import concatenate_datasets, load_dataset

math_datasets = [
    load_dataset("gsm8k", "main", split="train"),  # Grade school math
    load_dataset("aqua_rat", split="train"),       # Algebraic reasoning
    load_dataset("math_dataset", split="train"),   # Mathematical problems
]

# Reformat all to consistent format
def format_math_example(example, source):
    return {
        "instruction": example["question"],
        "response": example["answer"],
        "reasoning": example.get("rationale", ""),
        "source": source
    }

# 5. Numerical tokenization strategy
# Some models benefit from digit-by-digit tokenization
def preprocess_numbers(text):
    """Split large numbers for better learning"""
    import re

    # Find all numbers
    numbers = re.findall(r'\d+\.?\d*', text)

    for num in numbers:
        if len(num) > 4:
            # Add spaces between digits for large numbers
            spaced = ' '.join(num)
            text = text.replace(num, f"[{spaced}]")

    return text

# 6. Synthetic math data generation
def generate_arithmetic_dataset(num_examples=10000):
    import random
    examples = []

    operations = ['+', '-', '*', '/']

    for _ in range(num_examples):
        a = random.randint(1, 1000)
        b = random.randint(1, 1000)
        op = random.choice(operations)

        if op == '/':
            b = max(1, b)  # Avoid division by zero
            answer = round(a / b, 2)
        elif op == '+':
            answer = a + b
        elif op == '-':
            answer = a - b
        else:  # multiplication
            answer = a * b

        examples.append({
            "instruction": f"Calculate: {a} {op} {b}",
            "response": f"""Let me calculate {a} {op} {b}:

Step 1: Perform the operation
{a} {op} {b} = {answer}

Answer: {answer}"""
        })

    return examples

# 7. Training configuration for math
math_training_args = TrainingArguments(
    output_dir="./math-model",
    num_train_epochs=5,  # More epochs for complex reasoning
    per_device_train_batch_size=4,
    learning_rate=1e-5,  # Lower LR for careful learning
    warmup_ratio=0.1,
    logging_steps=50,
)

# 8. Evaluation on math benchmarks
from datasets import load_dataset

def evaluate_math_performance(model, tokenizer):
    gsm8k_test = load_dataset("gsm8k", "main", split="test")

    correct = 0
    total = 0

    for example in gsm8k_test:
        prompt = f"Question: {example['question']}\nAnswer:"
        inputs = tokenizer(prompt, return_tensors="pt").to(model.device)

        outputs = model.generate(
            **inputs,
            max_new_tokens=512,
            temperature=0.1,  # Low temperature for math
            do_sample=False
        )

        response = tokenizer.decode(outputs[0], skip_special_tokens=True)

        # Extract numerical answer
        predicted_answer = extract_answer(response)
        true_answer = extract_answer(example["answer"])

        if predicted_answer == true_answer:
            correct += 1
        total += 1

    accuracy = correct / total
    print(f"GSM8K Accuracy: {accuracy:.2%}")
    return accuracy

def extract_answer(text):
    """Extract final numerical answer from text"""
    import re
    # Look for patterns like "Answer: 42" or "= 42"
    patterns = [
        r'Answer:\s*(\d+\.?\d*)',
        r'=\s*(\d+\.?\d*)',
        r'####\s*(\d+\.?\d*)',  # GSM8K format
    ]

    for pattern in patterns:
        match = re.search(pattern, text)
        if match:
            return float(match.group(1))

    return None
```

**Key insight**: Mathematical reasoning requires step-by-step training data and careful evaluation

### Q68: How do I fine-tune for better code generation?
**A:** Code-specific fine-tuning strategies:
```python
# 1. Code-optimized training format
code_examples = [
    {
        "instruction": "Write a Python function to calculate factorial",
        "response": """```python
def factorial(n):
    \"\"\"
    Calculate the factorial of a number.

    Args:
        n (int): Non-negative integer

    Returns:
        int: Factorial of n
    \"\"\"
    if n == 0 or n == 1:
        return 1
    return n * factorial(n - 1)

# Test
print(factorial(5))  # Output: 120
```

Explanation:
- Base case: factorial(0) = factorial(1) = 1
- Recursive case: factorial(n) = n * factorial(n-1)
- Time complexity: O(n)
- Space complexity: O(n) due to recursion stack"""
    }
]

# 2. Multi-language code datasets
from datasets import load_dataset

code_datasets = [
    load_dataset("codeparrot/github-code", split="train"),
    load_dataset("bigcode/the-stack", split="train"),
    load_dataset("Vezora/Tested-22k-Python-Alpaca", split="train"),
]

# Filter by language
def filter_by_language(dataset, languages=["Python", "JavaScript", "Java"]):
    return dataset.filter(lambda x: x["language"] in languages)

# 3. Code quality filtering
def is_good_code(code_example):
    """Filter out low-quality code"""
    code = code_example["code"]

    checks = [
        len(code) > 50,  # Not too short
        len(code) < 2000,  # Not too long
        "def " in code or "class " in code or "function " in code,  # Has structure
        not has_syntax_errors(code),
        has_docstring(code) if "python" in code_example.get("language", "").lower() else True,
        average_line_length(code) < 120,  # Reasonable line length
    ]

    return all(checks)

def has_syntax_errors(code, language="python"):
    """Check for syntax errors"""
    try:
        if language == "python":
            compile(code, "<string>", "exec")
        return False
    except SyntaxError:
        return True

def has_docstring(code):
    """Check if functions have docstrings"""
    import ast
    try:
        tree = ast.parse(code)
        for node in ast.walk(tree):
            if isinstance(node, ast.FunctionDef):
                docstring = ast.get_docstring(node)
                if docstring:
                    return True
    except:
        pass
    return False

# 4. Instruction-following code format
def format_code_instruction(example):
    return f"""### Task:
{example['instruction']}

### Requirements:
- Write clean, efficient code
- Include error handling
- Add comments for clarity
- Provide usage examples

### Solution:
{example['code']}

### Explanation:
{example['explanation']}

### Time Complexity: {example.get('complexity', 'O(n)')}"""

# 5. Code-specific augmentation
def augment_code_examples(code):
    """Generate variations of code"""
    variations = []

    # Original
    variations.append(code)

    # Rename variables
    variations.append(rename_variables(code))

    # Different implementation
    variations.append(refactor_code(code))

    # Add type hints (for Python)
    variations.append(add_type_hints(code))

    return variations

# 6. Training with code-specific objectives
class CodeFineTuner:
    def __init__(self, model, tokenizer):
        self.model = model
        self.tokenizer = tokenizer

    def train_with_fill_in_middle(self, code_dataset):
        """
        Fill-in-the-middle training (used by GitHub Copilot)
        """
        formatted_examples = []

        for example in code_dataset:
            code = example["code"]
            lines = code.split('\n')

            # Randomly select middle portion to predict
            start = random.randint(0, len(lines) // 3)
            middle = random.randint(len(lines) // 3, 2 * len(lines) // 3)
            end = len(lines)

            prefix = '\n'.join(lines[:start])
            middle_part = '\n'.join(lines[start:middle])
            suffix = '\n'.join(lines[middle:end])

            # Format: <prefix><FILL><suffix> → <middle>
            fim_example = {
                "input": f"{prefix}<FILL>{suffix}",
                "output": middle_part
            }

            formatted_examples.append(fim_example)

        return formatted_examples

# 7. Code execution validation
def validate_code_output(model, test_cases):
    """Run generated code and check outputs"""
    import subprocess
    import json

    passed = 0
    total = len(test_cases)

    for test in test_cases:
        # Generate code
        prompt = f"Write a function that {test['description']}"
        code = model.generate(prompt)

        # Create test file
        test_code = f"""
{code}

# Test cases
{test['test_code']}
"""

        # Execute and capture output
        try:
            result = subprocess.run(
                ["python", "-c", test_code],
                capture_output=True,
                timeout=5,
                text=True
            )

            if result.returncode == 0 and result.stdout.strip() == test['expected_output']:
                passed += 1
        except subprocess.TimeoutExpired:
            print(f"Timeout on test: {test['description']}")
        except Exception as e:
            print(f"Error on test: {e}")

    accuracy = passed / total
    print(f"Pass@1 Accuracy: {accuracy:.2%}")
    return accuracy

# 8. Specialized model configurations
code_lora_config = LoraConfig(
    r=16,
    lora_alpha=32,
    target_modules=[
        "q_proj", "k_proj", "v_proj", "o_proj",
        "gate_proj", "up_proj", "down_proj",
        "lm_head"  # Include output layer for code
    ],
    lora_dropout=0.05,
    bias="none",
    task_type="CAUSAL_LM"
)

code_training_args = TrainingArguments(
    output_dir="./code-model",
    num_train_epochs=3,
    per_device_train_batch_size=4,
    gradient_accumulation_steps=8,
    learning_rate=2e-5,
    warmup_steps=500,
    logging_steps=100,
    save_steps=1000,
    max_grad_norm=1.0,
)

# 9. Evaluation on code benchmarks
"""
Benchmarks to evaluate:
- HumanEval: 164 Python programming problems
- MBPP (Mostly Basic Python Problems): 974 problems
- APPS: 10,000 competitive programming problems
- CodeContests: Programming competition problems
"""

from human_eval.data import read_problems, write_jsonl
from human_eval.evaluation import evaluate_functional_correctness

def evaluate_on_humaneval(model, tokenizer):
    problems = read_problems()

    samples = []
    for task_id, problem in problems.items():
        prompt = problem["prompt"]

        inputs = tokenizer(prompt, return_tensors="pt").to(model.device)
        outputs = model.generate(
            **inputs,
            max_new_tokens=512,
            temperature=0.2,
            num_return_sequences=1,
            do_sample=True
        )

        completion = tokenizer.decode(outputs[0], skip_special_tokens=True)

        samples.append({
            "task_id": task_id,
            "completion": completion
        })

    # Evaluate
    write_jsonl("samples.jsonl", samples)
    results = evaluate_functional_correctness("samples.jsonl")

    print(f"Pass@1: {results['pass@1']:.2%}")
    return results
```

### Q69: What is model quantization and how does it affect fine-tuning?
**A:** Quantization techniques for efficient training:
```python
# 1. 8-bit quantization (bitsandbytes)
from transformers import AutoModelForCausalLM, BitsAndBytesConfig
import torch

bnb_config_8bit = BitsAndBytesConfig(
    load_in_8bit=True,
    bnb_8bit_compute_dtype=torch.float16,
    bnb_8bit_use_double_quant=False,
)

model_8bit = AutoModelForCausalLM.from_pretrained(
    "meta-llama/Llama-2-7b-hf",
    quantization_config=bnb_config_8bit,
    device_map="auto"
)

# Reduces memory by ~50%
# Minimal accuracy loss (~1%)

# 2. 4-bit quantization (QLoRA)
bnb_config_4bit = BitsAndBytesConfig(
    load_in_4bit=True,
    bnb_4bit_quant_type="nf4",  # Normal Float 4 (better than standard 4-bit)
    bnb_4bit_compute_dtype=torch.bfloat16,
    bnb_4bit_use_double_quant=True,  # Nested quantization (quantize quantization constants)
)

model_4bit = AutoModelForCausalLM.from_pretrained(
    "meta-llama/Llama-2-70b-hf",  # Can fit 70B on single GPU!
    quantization_config=bnb_config_4bit,
    device_map="auto"
)

# Reduces memory by ~75%
# Small accuracy loss (~2-3%)

# 3. Quantization comparison
"""
Model Size | FP16  | 8-bit | 4-bit | Memory Savings
-----------|-------|-------|-------|---------------
7B params  | 14GB  | 7GB   | 3.5GB | 75% (4-bit)
13B params | 26GB  | 13GB  | 6.5GB | 75% (4-bit)
70B params | 140GB | 70GB  | 35GB  | 75% (4-bit)
"""

# 4. Post-training quantization (after fine-tuning)
from transformers import AutoTokenizer
from optimum.gptq import GPTQQuantizer, load_quantized_model

# Quantize a fine-tuned model
quantizer = GPTQQuantizer(
    bits=4,
    group_size=128,
    damp_percent=0.01
)

# Calibration data (small sample from training)
calibration_dataset = load_dataset("your_dataset", split="train[:1000]")

quantized_model = quantizer.quantize_model(
    model,
    tokenizer,
    calibration_dataset=calibration_dataset
)

# Save quantized model
quantized_model.save_pretrained("./model-gptq-4bit")

# 5. Mixed precision training
from accelerate import Accelerator

accelerator = Accelerator(mixed_precision="bf16")  # or "fp16"

model, optimizer, train_dataloader = accelerator.prepare(
    model, optimizer, train_dataloader
)

# Automatic mixed precision
for batch in train_dataloader:
    with accelerator.autocast():  # Automatic dtype handling
        outputs = model(**batch)
        loss = outputs.loss

    accelerator.backward(loss)
    optimizer.step()
    optimizer.zero_grad()

# 6. GGUF quantization (for llama.cpp deployment)
"""
After fine-tuning, convert to GGUF for CPU inference:

# Install llama.cpp
git clone https://github.com/ggerganov/llama.cpp
cd llama.cpp && make

# Convert model
python convert.py ../your-model --outfile model.gguf

# Quantize to different bit levels
./quantize model.gguf model-q4_0.gguf q4_0  # 4-bit
./quantize model.gguf model-q5_0.gguf q5_0  # 5-bit
./quantize model.gguf model-q8_0.gguf q8_0  # 8-bit

# Run inference
./main -m model-q4_0.gguf -p "Your prompt here"
"""

# 7. Dynamic quantization during inference
class DynamicQuantModel:
    def __init__(self, model_path):
        self.model_fp16 = AutoModelForCausalLM.from_pretrained(
            model_path,
            torch_dtype=torch.float16
        )

        self.model_4bit = AutoModelForCausalLM.from_pretrained(
            model_path,
            load_in_4bit=True
        )

    def generate(self, prompt, use_quantized=True):
        model = self.model_4bit if use_quantized else self.model_fp16

        inputs = tokenizer(prompt, return_tensors="pt").to(model.device)
        outputs = model.generate(**inputs, max_new_tokens=100)

        return tokenizer.decode(outputs[0], skip_special_tokens=True)

# 8. Quantization-aware training (QAT)
import torch.quantization as quant

def quantization_aware_training(model, train_loader):
    """Train with quantization simulation"""
    # Prepare model for QAT
    model.qconfig = quant.get_default_qat_qconfig('fbgemm')
    model_prepared = quant.prepare_qat(model, inplace=False)

    # Train normally
    for batch in train_loader:
        outputs = model_prepared(**batch)
        loss = outputs.loss
        loss.backward()
        optimizer.step()

    # Convert to quantized model
    model_quantized = quant.convert(model_prepared.eval(), inplace=False)

    return model_quantized

# 9. Comparing quantized model performance
def evaluate_quantization_impact(base_model, quantized_models):
    """Measure accuracy vs speed vs memory"""
    results = []

    test_prompts = load_test_prompts()

    for name, model in [("FP16", base_model)] + quantized_models:
        import time

        # Measure memory
        torch.cuda.reset_peak_memory_stats()

        # Measure speed and accuracy
        start_time = time.time()
        accuracy = evaluate_accuracy(model, test_prompts)
        elapsed = time.time() - start_time

        memory_mb = torch.cuda.max_memory_allocated() / (1024 ** 2)

        results.append({
            "name": name,
            "accuracy": accuracy,
            "time_sec": elapsed,
            "memory_mb": memory_mb,
            "tokens_per_sec": len(test_prompts) * 100 / elapsed
        })

    return pd.DataFrame(results)

# Typical results:
"""
Format  | Accuracy | Speed | Memory | Use Case
--------|----------|-------|--------|------------------
FP16    | 100%     | 1x    | 14GB   | Max quality
8-bit   | 99%      | 0.9x  | 7GB    | Good balance
4-bit   | 97%      | 0.8x  | 3.5GB  | Limited VRAM
GGUF Q4 | 96%      | 1.5x  | 3GB    | CPU inference
"""
```

**Recommendation**: Use 4-bit quantization (QLoRA) for fine-tuning large models on limited hardware

### Q70: How do I implement federated learning for privacy-preserving fine-tuning?
**A:** Federated fine-tuning approaches:
```python
import torch
import copy
from collections import OrderedDict

# 1. Federated Averaging (FedAvg)
class FederatedFineTuner:
    def __init__(self, global_model, num_clients=5):
        self.global_model = global_model
        self.num_clients = num_clients
        self.client_models = [
            copy.deepcopy(global_model) for _ in range(num_clients)
        ]

    def train_round(self, client_datasets, local_epochs=1):
        """One round of federated training"""
        client_weights = []
        client_sizes = []

        # Each client trains locally
        for client_id, (model, dataset) in enumerate(zip(self.client_models, client_datasets)):
            print(f"Training client {client_id + 1}/{self.num_clients}")

            # Local training
            self.train_local(model, dataset, epochs=local_epochs)

            # Collect weights and dataset size
            client_weights.append(copy.deepcopy(model.state_dict()))
            client_sizes.append(len(dataset))

        # Aggregate weights (weighted by dataset size)
        self.aggregate_weights(client_weights, client_sizes)

        # Distribute updated global model to clients
        for client_model in self.client_models:
            client_model.load_state_dict(self.global_model.state_dict())

    def train_local(self, model, dataset, epochs=1):
        """Train model on local client data"""
        model.train()
        optimizer = torch.optim.AdamW(model.parameters(), lr=1e-5)

        dataloader = DataLoader(dataset, batch_size=4, shuffle=True)

        for epoch in range(epochs):
            for batch in dataloader:
                optimizer.zero_grad()

                inputs = tokenizer(
                    batch["text"],
                    return_tensors="pt",
                    padding=True,
                    truncation=True
                ).to(model.device)

                outputs = model(**inputs, labels=inputs["input_ids"])
                loss = outputs.loss

                loss.backward()
                optimizer.step()

    def aggregate_weights(self, client_weights, client_sizes):
        """Weighted average of client models"""
        total_size = sum(client_sizes)

        # Initialize with zeros
        global_dict = OrderedDict()
        for key in client_weights[0].keys():
            global_dict[key] = torch.zeros_like(client_weights[0][key])

        # Weighted sum
        for client_weight, size in zip(client_weights, client_sizes):
            weight_factor = size / total_size

            for key in global_dict.keys():
                global_dict[key] += weight_factor * client_weight[key]

        # Update global model
        self.global_model.load_state_dict(global_dict)

# 2. Differential Privacy for Federated Learning
from opacus import PrivacyEngine
from opacus.utils.batch_memory_manager import BatchMemoryManager

class PrivateFederatedFineTuner(FederatedFineTuner):
    def __init__(self, global_model, num_clients=5, epsilon=8.0, delta=1e-5):
        super().__init__(global_model, num_clients)
        self.epsilon = epsilon  # Privacy budget
        self.delta = delta

    def train_local(self, model, dataset, epochs=1):
        """Train with differential privacy"""
        optimizer = torch.optim.AdamW(model.parameters(), lr=1e-5)

        # Attach privacy engine
        privacy_engine = PrivacyEngine()

        model, optimizer, dataloader = privacy_engine.make_private(
            module=model,
            optimizer=optimizer,
            data_loader=DataLoader(dataset, batch_size=4),
            noise_multiplier=1.0,
            max_grad_norm=1.0,
        )

        # Train with DP
        model.train()
        for epoch in range(epochs):
            with BatchMemoryManager(
                data_loader=dataloader,
                max_physical_batch_size=2,
                optimizer=optimizer
            ) as memory_safe_loader:
                for batch in memory_safe_loader:
                    optimizer.zero_grad()

                    outputs = model(**batch, labels=batch["input_ids"])
                    loss = outputs.loss

                    loss.backward()
                    optimizer.step()

        # Check privacy spent
        epsilon_spent = privacy_engine.get_epsilon(delta=self.delta)
        print(f"Privacy spent: ε = {epsilon_spent:.2f}")

# 3. Secure Aggregation (prevents server from seeing individual updates)
import tenseal as ts  # Homomorphic encryption

class SecureAggregation:
    def __init__(self):
        # Create encryption context
        self.context = ts.context(
            ts.SCHEME_TYPE.CKKS,
            poly_modulus_degree=8192,
            coeff_mod_bit_sizes=[60, 40, 40, 60]
        )
        self.context.generate_galois_keys()
        self.context.global_scale = 2**40

    def encrypt_model_update(self, model_update):
        """Encrypt model weights before sending to server"""
        encrypted_update = {}

        for key, tensor in model_update.items():
            # Flatten and encrypt
            flat_tensor = tensor.cpu().flatten().tolist()
            encrypted = ts.ckks_vector(self.context, flat_tensor)
            encrypted_update[key] = encrypted

        return encrypted_update

    def aggregate_encrypted(self, encrypted_updates):
        """Sum encrypted updates without decrypting"""
        aggregated = {}

        for key in encrypted_updates[0].keys():
            # Homomorphic addition
            aggregated[key] = sum(
                [update[key] for update in encrypted_updates]
            )

        return aggregated

    def decrypt_and_average(self, aggregated, num_clients):
        """Decrypt the aggregated result"""
        decrypted = {}

        for key, encrypted_tensor in aggregated.items():
            # Decrypt
            decrypted_list = encrypted_tensor.decrypt()

            # Average
            averaged = [x / num_clients for x in decrypted_list]

            # Reshape back
            decrypted[key] = torch.tensor(averaged).reshape(original_shape)

        return decrypted

# 4. Federated Learning with LoRA (more efficient)
class FederatedLoRAFineTuner:
    """Only share LoRA adapters (much smaller), keep base model frozen"""

    def __init__(self, base_model, lora_config, num_clients=5):
        self.base_model = base_model

        # Create LoRA models for each client
        self.client_models = []
        for _ in range(num_clients):
            model = copy.deepcopy(base_model)
            model = get_peft_model(model, lora_config)
            self.client_models.append(model)

    def aggregate_lora_weights(self):
        """Only aggregate LoRA adapter weights (very small)"""
        # Extract LoRA weights from each client
        lora_weights = []
        for client_model in self.client_models:
            # Only get trainable parameters (LoRA adapters)
            lora_state = {
                k: v for k, v in client_model.state_dict().items()
                if "lora" in k
            }
            lora_weights.append(lora_state)

        # Average LoRA weights
        aggregated_lora = {}
        for key in lora_weights[0].keys():
            aggregated_lora[key] = torch.stack([
                w[key] for w in lora_weights
            ]).mean(dim=0)

        # Update all clients with aggregated LoRA weights
        for client_model in self.client_models:
            client_state = client_model.state_dict()
            client_state.update(aggregated_lora)
            client_model.load_state_dict(client_state)

# 5. Practical deployment
def run_federated_fine_tuning():
    # Load base model
    base_model = AutoModelForCausalLM.from_pretrained("meta-llama/Llama-2-7b-hf")

    # Simulate client datasets (in practice, these stay on-device)
    client_datasets = [
        load_dataset("client_1_data"),
        load_dataset("client_2_data"),
        load_dataset("client_3_data"),
    ]

    # Initialize federated trainer
    fed_trainer = FederatedFineTuner(base_model, num_clients=3)

    # Train for multiple rounds
    num_rounds = 10
    for round_num in range(num_rounds):
        print(f"\n=== Round {round_num + 1}/{num_rounds} ===")

        fed_trainer.train_round(
            client_datasets,
            local_epochs=1  # Each client trains for 1 epoch locally
        )

        # Evaluate global model
        eval_metrics = evaluate(fed_trainer.global_model)
        print(f"Global model metrics: {eval_metrics}")

    # Save final global model
    fed_trainer.global_model.save_pretrained("./federated-model")

# 6. Comparison: Centralized vs Federated
"""
Aspect              | Centralized          | Federated
--------------------|----------------------|----------------------
Data Privacy        | All data on server   | Data stays on device
Communication Cost  | High (all data)      | Low (only models)
Training Speed      | Fast (parallel GPU)  | Slower (sequential)
Data Requirements   | Centralized storage  | Distributed
Compliance          | GDPR concerns        | Privacy-preserving
Use Cases           | Public datasets      | Medical, personal data
"""
```

**Use cases**: Healthcare data, personal device data, cross-organization collaboration

(Continuing with remaining questions Q71-Q100...)

### Q71: How do I fine-tune for low-resource languages?
**A:** Strategies for low-resource language fine-tuning:
```python
# 1. Cross-lingual transfer
from transformers import AutoModelForCausalLM, AutoTokenizer

# Start with multilingual model
multilingual_model = AutoModelForCausalLM.from_pretrained("facebook/xglm-7.5B")
# or "bigscience/bloom-7b1" (supports 46+ languages)

# 2. Data augmentation via back-translation
from transformers import MarianMTModel, MarianTokenizer

def back_translate(text, source_lang="en", intermediate_lang="de"):
    """Translate to intermediate language and back for augmentation"""
    # en -> de
    model_name_fwd = f"Helsinki-NLP/opus-mt-{source_lang}-{intermediate_lang}"
    tokenizer_fwd = MarianTokenizer.from_pretrained(model_name_fwd)
    model_fwd = MarianMTModel.from_pretrained(model_name_fwd)

    # de -> en
    model_name_back = f"Helsinki-NLP/opus-mt-{intermediate_lang}-{source_lang}"
    tokenizer_back = MarianTokenizer.from_pretrained(model_name_back)
    model_back = MarianMTModel.from_pretrained(model_name_back)

    # Forward translation
    inputs = tokenizer_fwd(text, return_tensors="pt", padding=True)
    translated = model_fwd.generate(**inputs)
    intermediate_text = tokenizer_fwd.decode(translated[0], skip_special_tokens=True)

    # Back translation
    inputs = tokenizer_back(intermediate_text, return_tensors="pt", padding=True)
    back_translated = model_back.generate(**inputs)
    augmented_text = tokenizer_back.decode(back_translated[0], skip_special_tokens=True)

    return augmented_text

# Augment limited data
def augment_low_resource_dataset(dataset, augmentation_factor=3):
    augmented = []

    for example in dataset:
        # Original
        augmented.append(example)

        # Back-translated variations
        for _ in range(augmentation_factor):
            aug_text = back_translate(example["text"])
            augmented.append({**example, "text": aug_text})

    return augmented

# 3. Vocabulary adaptation
def adapt_tokenizer_for_language(base_tokenizer, language_corpus, new_vocab_size=5000):
    """Extend tokenizer with language-specific tokens"""
    from tokenizers import Tokenizer, trainers, models

    # Train new tokenizer on language corpus
    new_tokenizer = base_tokenizer.train_new_from_iterator(
        language_corpus,
        vocab_size=new_vocab_size
    )

    # Merge with base tokenizer
    combined_vocab = list(set(
        list(base_tokenizer.get_vocab().keys()) +
        list(new_tokenizer.get_vocab().keys())
    ))

    return combined_vocab

# 4. Few-shot prompting with high-resource language
def create_code_switched_examples(low_resource_data, high_resource_lang="en"):
    """Mix high-resource examples as few-shot context"""
    enhanced_examples = []

    for lr_example in low_resource_data:
        # Add English few-shot examples as context
        prompt = f"""Here are some examples in English:
Example 1: What is AI? -> AI is Artificial Intelligence.
Example 2: How are you? -> I am doing well, thank you.

Now in {lr_example['language']}:
Question: {lr_example['question']}
Answer: {lr_example['answer']}"""

        enhanced_examples.append({"text": prompt})

    return enhanced_examples

# 5. Multilingual knowledge distillation
def distill_from_high_resource_model(
    teacher_model,  # High-resource model (e.g., English-only)
    student_model,  # Low-resource model
    parallel_data   # Parallel corpus (translations)
):
    """Transfer knowledge from high-resource to low-resource model"""

    from transformers import Trainer

    class DistillationTrainer(Trainer):
        def __init__(self, teacher, *args, **kwargs):
            super().__init__(*args, **kwargs)
            self.teacher = teacher
            self.teacher.eval()

        def compute_loss(self, model, inputs, return_outputs=False):
            # Student predictions on low-resource text
            student_outputs = model(**inputs)

            # Teacher predictions on parallel high-resource text
            with torch.no_grad():
                teacher_inputs = self.get_parallel_inputs(inputs)
                teacher_outputs = self.teacher(**teacher_inputs)

            # Distillation loss
            distill_loss = F.kl_div(
                F.log_softmax(student_outputs.logits / 2.0, dim=-1),
                F.softmax(teacher_outputs.logits / 2.0, dim=-1),
                reduction="batchmean"
            ) * (2.0 ** 2)

            # Combined loss
            loss = 0.5 * student_outputs.loss + 0.5 * distill_loss

            return (loss, student_outputs) if return_outputs else loss

    trainer = DistillationTrainer(
        teacher=teacher_model,
        model=student_model,
        args=training_args,
        train_dataset=parallel_data
    )

    trainer.train()

# 6. Synthetic data generation
def generate_synthetic_low_resource_data(base_model, seed_examples, target_lang):
    """Use model to generate more training data"""
    from openai import OpenAI

    client = OpenAI()

    generated_data = []

    for seed in seed_examples:
        prompt = f"""Generate 5 question-answer pairs in {target_lang} similar to this example:

Example:
Q: {seed['question']}
A: {seed['answer']}

Generate 5 more diverse examples in the same language and style:"""

        response = client.chat.completions.create(
            model="gpt-4",
            messages=[{"role": "user", "content": prompt}],
            temperature=0.9
        )

        # Parse generated examples
        generated_text = response.choices[0].message.content
        parsed_examples = parse_qa_pairs(generated_text)
        generated_data.extend(parsed_examples)

    return generated_data

# 7. Training configuration for low-resource
low_resource_config = TrainingArguments(
    output_dir=f"./model-{language}",
    num_train_epochs=10,  # More epochs for limited data
    per_device_train_batch_size=2,
    gradient_accumulation_steps=16,
    learning_rate=5e-5,  # Higher LR for faster adaptation
    warmup_ratio=0.2,  # Longer warmup
    weight_decay=0.01,
    save_steps=100,
    eval_steps=50,
    load_best_model_at_end=True,
    metric_for_best_model="eval_loss",
)

# 8. Zero-shot cross-lingual evaluation
def evaluate_cross_lingual_transfer(model, test_languages):
    """Test model on multiple languages"""
    results = {}

    for lang in test_languages:
        test_set = load_dataset(f"xnli_{lang}", split="test")  # Example

        accuracy = evaluate_on_dataset(model, test_set)
        results[lang] = accuracy
        print(f"{lang}: {accuracy:.2%}")

    return results
```

**Key insight**: Leverage multilingual models, translation, and data augmentation for low-resource languages

### Q72: What are learning rate schedules and which should I use?
**A:** Learning rate schedulers optimize training:
- **Linear decay**: Gradually reduce LR from initial to 0
- **Cosine annealing**: Smooth cosine decay, better for longer training
- **Warmup + decay**: Start low, ramp up, then decay (most common)
- **Constant with warmup**: Warmup then constant (for LoRA)

**Recommended**: `cosine` with `warmup_ratio=0.1` for most fine-tuning tasks

### Q73: How do I handle overfitting in fine-tuning?
**A:** Strategies to prevent overfitting:
1. **Early stopping**: Monitor validation loss, stop when increasing
2. **Dropout**: Increase dropout rate (0.1-0.2)
3. **Weight decay**: Use 0.01-0.1 regularization
4. **Data augmentation**: Increase training data variety
5. **LoRA with smaller rank**: Use r=4-8 instead of 16
6. **Mix general data**: Add general-purpose examples
7. **Reduce epochs**: Train for fewer epochs

### Q74: What is the difference between LoRA rank (r) and alpha?
**A:**
- **Rank (r)**: Dimensionality of LoRA matrices (4, 8, 16, 32)
  - Lower r = fewer parameters, faster, may underfit
  - Higher r = more capacity, slower, may overfit
  - Default: 8-16
- **Alpha**: Scaling factor for LoRA updates
  - Controls magnitude of adaptations
  - Typically set to 2×rank (if r=16, alpha=32)
  - Higher alpha = stronger fine-tuning effect

### Q75: How do I fine-tune for specific writing styles or tones?
**A:** Style-specific fine-tuning:
1. Curate style-consistent dataset (formal, casual, technical, creative)
2. Add style prefixes: `[FORMAL]`, `[CASUAL]`, `[TECHNICAL]`
3. Use style-transfer datasets
4. Include style instructions in prompts
5. Evaluate with style classifiers
6. Use DPO for preference-based style alignment

### Q76: What is the role of temperature and top-p in fine-tuned model inference?
**A:** Generation parameters:
- **Temperature** (0.1-2.0):
  - Low (0.1-0.5): Deterministic, factual tasks
  - Medium (0.7-0.9): Balanced creativity
  - High (1.0-2.0): Creative, diverse outputs
- **Top-p/nucleus sampling** (0.9-0.95):
  - Samples from smallest set of tokens with cumulative probability p
  - More consistent than pure sampling
  - Default: 0.9

**For fine-tuned models**: Start with temperature=0.7, top_p=0.9, adjust based on task

### Q77: How do I monitor GPU utilization and optimize training speed?
**A:** Optimization techniques:
1. **Monitor**: `nvidia-smi -l 1` or `nvtop`
2. **Increase batch size**: Use max that fits in VRAM
3. **Gradient accumulation**: Simulate larger batches
4. **Mixed precision**: Use `fp16=True` or `bf16=True`
5. **Flash Attention 2**: 2-3x faster attention
6. **Gradient checkpointing**: Trade compute for memory
7. **Num workers**: Set `dataloader_num_workers=4`
8. **Pin memory**: `dataloader_pin_memory=True`

### Q78: What is the difference between greedy, beam search, and sampling?
**A:** Decoding strategies:
- **Greedy**: Always pick highest probability token (fast, deterministic, repetitive)
- **Beam search**: Keep top-k sequences (better quality, slower, still repetitive)
- **Sampling**: Probabilistic selection (creative, diverse, use with temperature)
- **Top-k sampling**: Sample from top k tokens
- **Nucleus (top-p)**: Sample from cumulative probability p

**For fine-tuned models**: Use sampling with temperature for creative tasks, greedy for factual

### Q79: How do I handle special tokens and padding correctly?
**A:** Token handling:
```python
# Set pad token
tokenizer.pad_token = tokenizer.eos_token
tokenizer.padding_side = "right"  # Important for causal LM

# Add special tokens
special_tokens = {"additional_special_tokens": ["<TOOL>", "</TOOL>"]}
tokenizer.add_special_tokens(special_tokens)
model.resize_token_embeddings(len(tokenizer))

# Proper padding
inputs = tokenizer(
    texts,
    padding=True,  # Pad to longest in batch
    truncation=True,
    max_length=512,
    return_tensors="pt"
)

# Ignore padding in loss
labels = inputs["input_ids"].clone()
labels[labels == tokenizer.pad_token_id] = -100  # Ignore index
```

### Q80: What metrics should I track during fine-tuning?
**A:** Essential metrics:
1. **Training loss**: Should decrease steadily
2. **Validation loss**: Should decrease, watch for divergence from training
3. **Perplexity**: exp(loss), lower is better
4. **Learning rate**: Track schedule changes
5. **Gradient norm**: Watch for exploding gradients
6. **GPU memory**: Ensure not OOM
7. **Tokens/second**: Training throughput
8. **Task-specific metrics**: Accuracy, F1, BLEU, etc.

Use W&B, TensorBoard, or MLflow for tracking

### Q81: How do I fine-tune for multi-turn conversation understanding?
**A:** Conversation fine-tuning:
1. Format with conversation structure (ChatML, ShareGPT)
2. Include full conversation history in context
3. Train on turn-level objectives
4. Use attention masks to separate turns
5. Add role tokens (USER, ASSISTANT)
6. Evaluate on conversation coherence
7. Test multi-turn consistency

### Q82: What is the difference between loss on instructions vs completions?
**A:** Loss masking strategies:
```python
# Option 1: Compute loss on everything
loss_on = "all"

# Option 2: Loss only on completions (recommended)
from trl import DataCollatorForCompletionOnlyLM

response_template = "[/INST]"  # Llama 2 format
collator = DataCollatorForCompletionOnlyLM(
    response_template=response_template,
    tokenizer=tokenizer
)
# Only computes loss on text after [/INST]
```
**Best practice**: Compute loss only on completions for instruction fine-tuning

### Q83: How do I fine-tune for better summarization?
**A:** Summarization fine-tuning:
1. Use summarization datasets (CNN/DailyMail, XSum)
2. Control length with tokens or explicit instructions
3. Train with ROUGE metric optimization
4. Use extractive + abstractive examples
5. Include length constraints in prompts
6. Evaluate with ROUGE-1, ROUGE-2, ROUGE-L
7. Use DPO for preference-based summary quality

### Q84: What is the impact of sequence length on fine-tuning?
**A:** Sequence length considerations:
- **Shorter (256-512 tokens)**:
  - Faster training
  - Less memory
  - More batches per dataset
  - May truncate important context
- **Longer (2048-4096 tokens)**:
  - Full context preserved
  - Slower training
  - Higher memory usage
  - Better for long-form tasks

**Best practice**: Match sequence length to your task's typical input/output length

### Q85: How do I implement active learning for fine-tuning?
**A:** Active learning workflow:
1. Train initial model on small labeled dataset
2. Use model to predict on unlabeled pool
3. Select uncertain examples (high entropy, low confidence)
4. Get labels for selected examples (human annotation)
5. Add to training set and retrain
6. Repeat until performance plateaus

**Uncertainty sampling**:
```python
def select_uncertain_examples(model, unlabeled_data, n=100):
    uncertainties = []
    for example in unlabeled_data:
        logits = model(example)
        probs = F.softmax(logits, dim=-1)
        entropy = -(probs * torch.log(probs)).sum()
        uncertainties.append((example, entropy))

    # Select highest entropy
    uncertainties.sort(key=lambda x: x[1], reverse=True)
    return [x[0] for x in uncertainties[:n]]
```

### Q86: What is the difference between supervised fine-tuning (SFT) and conditional training?
**A:**
- **SFT**: Train on (input, output) pairs with standard CE loss
- **Conditional training**: Train to maximize P(output|input, condition)

Conditions can be: style, domain, length, format

### Q87: How do I handle out-of-distribution (OOD) examples after fine-tuning?
**A:** OOD detection and handling:
1. **Train OOD detector**: Classify in-distribution vs OOD
2. **Confidence thresholding**: Return "unknown" for low-confidence predictions
3. **Ensemble predictions**: Multiple models agreeing = higher confidence
4. **Mahalanobis distance**: Measure distance from training distribution
5. **Add OOD examples to training**: Teach model to abstain
6. **Use calibration**: Temperature scaling for better confidence estimates

### Q88: What is importance weighting and when should I use it?
**A:** Importance weighting balances dataset:
```python
from torch.utils.data import WeightedRandomSampler

# Calculate example importance
importance_weights = calculate_importance(dataset)
# e.g., rare classes get higher weight

sampler = WeightedRandomSampler(
    weights=importance_weights,
    num_samples=len(dataset),
    replacement=True
)

dataloader = DataLoader(dataset, sampler=sampler)
```
**Use when**: Imbalanced classes, domain shift, prioritizing certain examples

### Q89: How do I implement checkpoint averaging?
**A:** Model soup / checkpoint averaging:
```python
def average_checkpoints(checkpoint_paths):
    """Average multiple checkpoint weights"""
    state_dicts = [
        torch.load(path)["model_state_dict"]
        for path in checkpoint_paths
    ]

    averaged = {}
    for key in state_dicts[0].keys():
        averaged[key] = torch.stack([
            sd[key] for sd in state_dicts
        ]).mean(dim=0)

    model.load_state_dict(averaged)
    return model

# Average last 3 checkpoints
checkpoints = ["./ckpt-1000", "./ckpt-1100", "./ckpt-1200"]
averaged_model = average_checkpoints(checkpoints)
```
**Benefit**: Often better than single best checkpoint

### Q90: What is the role of dropout in fine-tuning?
**A:** Dropout for regularization:
- **During training**: Randomly drop neurons (default 0.1)
- **Increase for overfitting**: Use 0.2-0.3
- **LoRA dropout**: Separate dropout for LoRA layers
- **Attention dropout**: Dropout in attention mechanism
- **Embedding dropout**: Rarely used

**Best practice**: Keep default (0.1) unless overfitting is observed

### Q91: How do I fine-tune for extraction tasks (NER, relation extraction)?
**A:** Extraction-specific fine-tuning:
1. **Token classification approach**: Use `AutoModelForTokenClassification`
2. **Seq2seq approach**: Generate extraction as text
3. **Format as instructions**: "Extract all person names from: ..."
4. **Use BIO tagging**: B-PER, I-PER, O
5. **Entity linking**: Map extractions to knowledge base
6. **Evaluate with F1**: Precision and recall on exact matches

### Q92: What is gradient accumulation and how do I use it?
**A:** Gradient accumulation simulates larger batches:
```python
# Effective batch size = per_device_batch * accumulation * num_gpus
training_args = TrainingArguments(
    per_device_train_batch_size=2,  # Fits in memory
    gradient_accumulation_steps=8,  # Accumulate gradients
    # Effective batch size = 2 * 8 = 16
)
```
**Benefits**: Train with larger effective batch size on limited memory
**Trade-off**: Slower training (more forward passes per update)

### Q93: How do I implement label smoothing in fine-tuning?
**A:** Label smoothing prevents overconfidence:
```python
from torch.nn import CrossEntropyLoss

# Instead of hard targets [0, 0, 1, 0]
# Use smoothed [0.05, 0.05, 0.8, 0.05]

loss_fn = CrossEntropyLoss(label_smoothing=0.1)

# In Trainer
training_args = TrainingArguments(
    label_smoothing_factor=0.1,  # Typical: 0.1
    ...
)
```
**Benefit**: Better calibration, less overfitting

### Q94: What is the difference between fine-tuning the last layer vs all layers?
**A:**
- **Last layer only**: Fast, limited adaptation, good for similar domains
- **Last few layers**: Balance between speed and adaptation
- **All layers (full fine-tuning)**: Best performance, slowest, most memory
- **LoRA (recommended)**: Adapts all layers efficiently

**Progressive unfreezing**: Start with last layer, gradually unfreeze more

### Q95: How do I handle imbalanced fine-tuning datasets?
**A:** Strategies for class imbalance:
1. **Oversample minority**: Duplicate rare examples
2. **Undersample majority**: Reduce common examples
3. **Class weights**: Weight loss by inverse frequency
4. **Focal loss**: Focus on hard examples
5. **Data augmentation**: Generate synthetic minority examples
6. **SMOTE**: Synthetic minority oversampling (for embeddings)
7. **Stratified sampling**: Ensure balanced batches

### Q96: What is perplexity and how do I interpret it?
**A:** Perplexity measures model uncertainty:
- **Formula**: PPL = exp(cross_entropy_loss)
- **Interpretation**: Average branching factor / "surprise"
- **Lower is better**: PPL of 10 = model is ~10-way confused
- **Typical values**:
  - Good fine-tuned model: 5-20
  - Base model: 20-100
  - Poor model: >100

**Use for**: Comparing models, detecting overfitting (train vs val PPL)

### Q97: How do I fine-tune for better instruction following?
**A:** Instruction adherence:
1. Use high-quality instruction datasets (Alpaca, Dolly, ShareGPT)
2. Include diverse instruction formats
3. Train on task decomposition
4. Add "follow instructions precisely" in system prompt
5. Use RLHF or DPO for alignment
6. Evaluate with instruction-following benchmarks
7. Include negative examples (what NOT to do)

### Q98: What is the impact of random seeds on fine-tuning?
**A:** Random seed controls reproducibility:
```python
import random
import numpy as np
import torch

def set_seed(seed=42):
    random.seed(seed)
    np.random.seed(seed)
    torch.manual_seed(seed)
    torch.cuda.manual_seed_all(seed)
    torch.backends.cudnn.deterministic = True

set_seed(42)  # For reproducibility
```
**Impact**: Different seeds can cause 1-5% performance variance
**Best practice**: Run with 3 seeds, report mean and std

### Q99: How do I fine-tune for better question answering?
**A:** QA fine-tuning strategies:
1. **Extractive QA**: Fine-tune on SQuAD format
2. **Abstractive QA**: Generate answers from context
3. **Open-domain QA**: Combine retrieval + generation
4. **Multi-hop QA**: Train on reasoning chains
5. **Conversational QA**: Include dialogue history
6. **Evaluate with EM/F1**: Exact match and token overlap
7. **Add "based on the context" training signal

### Q100: What are the most common fine-tuning mistakes and how to avoid them?
**A:** Common pitfalls and solutions:

**❌ Mistakes:**
1. **Not reading the base model documentation** → Use wrong chat format
2. **Training on test set** → Overly optimistic results
3. **Ignoring validation loss** → Missing overfitting
4. **Using outdated base models** → Missing latest improvements
5. **Not saving checkpoints** → Lose progress from crashes
6. **Wrong learning rate** → Training instability or slow convergence
7. **Insufficient data quality** → Garbage in, garbage out
8. **Not testing on real data** → Model fails in production
9. **Forgetting to set pad_token** → Training errors
10. **Not monitoring GPU memory** → OOM crashes

**✅ Best Practices:**
1. **Always use validation set** for hyperparameter tuning
2. **Start with proven hyperparameters** (see Q48)
3. **Save checkpoints frequently** (every 100-500 steps)
4. **Test on held-out data** that mimics production
5. **Document everything** (data sources, preprocessing, hyperparameters)
6. **Use version control** for models (Hugging Face Hub, MLflow)
7. **Monitor training curves** (loss, LR, gradients)
8. **Start small, scale up** (test on 1000 examples first)
9. **Use early stopping** to prevent overfitting
10. **Compare to baselines** (prompting, zero-shot, few-shot)

---

## Conclusion

Fine-Tuning Large Language Models has become significantly more accessible with modern techniques like LoRA, QLoRA, and frameworks like Hugging Face Transformers. Key takeaways:

1. **Start with pre-trained models**: Fine-tuning is far more practical than training from scratch
2. **Use parameter-efficient methods**: LoRA and QLoRA enable fine-tuning on consumer hardware
3. **Data quality matters most**: 1,000 high-quality examples beat 100,000 poor ones
4. **Choose the right approach**: Match your fine-tuning method to your resources and goals
5. **Monitor and evaluate**: Track training metrics and test thoroughly before deployment
6. **Leverage the ecosystem**: Use proven tools, datasets, and community resources
7. **Iterate continuously**: Fine-tuning is an iterative process of data and hyperparameter refinement

## Additional Resources

- **Frameworks**: Hugging Face Transformers, PEFT, TRL, Axolotl, Unsloth
- **Datasets**: Hugging Face Datasets, Alpaca, ShareGPT, FLAN
- **Papers**: "LoRA: Low-Rank Adaptation", "QLoRA", "RLHF", "DPO"
- **Communities**: Hugging Face Forums, r/LocalLLaMA, EleutherAI Discord
- **Tutorials**: Hugging Face Course, Fast.ai, DeepLearning.AI

---

*Document Version: 1.0*
*Extracted from: Training Large Language Models: 100 Essential Q&A*
*Last Updated: 2025-12-12*

Fine-tuning Large Language Models has become significantly more accessible with modern techniques like LoRA, QLoRA, and frameworks like Hugging Face Transformers. Key takeaways:

1. **Start with pre-trained models**: Fine-tuning is far more practical than training from scratch
2. **Use parameter-efficient methods**: LoRA and QLoRA enable fine-tuning on consumer hardware
3. **Data quality matters most**: 1,000 high-quality examples beat 100,000 poor ones
4. **Choose the right approach**: Match your fine-tuning method to your resources and goals
5. **Monitor and evaluate**: Track training metrics and test thoroughly before deployment
6. **Leverage the ecosystem**: Use proven tools, datasets, and community resources
7. **Iterate continuously**: Fine-tuning is an iterative process of data and hyperparameter refinement

## Additional Resources

- **Frameworks**: Hugging Face Transformers, PEFT, TRL, Axolotl, Unsloth
- **Datasets**: Hugging Face Datasets, Alpaca, ShareGPT, FLAN
- **Papers**: "LoRA: Low-Rank Adaptation", "QLoRA", "RLHF", "DPO"
- **Communities**: Hugging Face Forums, r/LocalLLaMA, EleutherAI Discord
- **Tutorials**: Hugging Face Course, Fast.ai, DeepLearning.AI

---

*Document Version: 1.0*
*Extracted from: Training Large Language Models: 100 Essential Q&A*
*Last Updated: 2025-12-12*
