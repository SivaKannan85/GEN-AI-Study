# HuggingFace & Transformers - 100 Q&A (Simplified)

## Table of Contents
1. [Fundamentals (Q1-Q12)](#fundamentals)
2. [Models & Pipelines (Q13-Q25)](#models-pipelines)
3. [Fine-tuning & Training (Q26-Q37)](#fine-tuning-training)
4. [Production & Advanced (Q38-Q50)](#production-advanced)
5. [Advanced Training Techniques (Q51-Q65)](#advanced-training)
6. [Model Optimization (Q66-Q80)](#model-optimization)
7. [Expert Topics (Q81-Q100)](#expert-topics)

---

## Fundamentals

### Q1: What is HuggingFace?
**Key Points:**
- AI platform providing 100K+ pre-trained models and 10K+ datasets
- GitHub for ML models with sharing, collaboration, and deployment features
- Includes Transformers library, Hub, Spaces, and Inference API

```python
from transformers import pipeline
classifier = pipeline("sentiment-analysis")
result = classifier("I love this!")
# [{'label': 'POSITIVE', 'score': 0.9998}]
```

---

### Q2: What are Transformers?
**Key Points:**
- Neural network architecture using self-attention to process entire sequences simultaneously
- Captures long-range dependencies better than RNNs
- Foundation of modern NLP (BERT, GPT, T5)

```python
# Architecture types:
# Encoder-only: BERT (classification, NER)
# Decoder-only: GPT (text generation)
# Encoder-Decoder: T5 (translation, summarization)
```

---

### Q3: What is the Transformers library?
**Key Points:**
- Python library for loading and using pre-trained models
- Supports NLP, vision, audio, and multimodal tasks
- Provides easy APIs (pipelines) and low-level control

```python
from transformers import pipeline, AutoModel, AutoTokenizer

# High-level
pipe = pipeline("text-generation", model="gpt2")

# Low-level
model = AutoModel.from_pretrained("bert-base-uncased")
tokenizer = AutoTokenizer.from_pretrained("bert-base-uncased")
```

---

### Q4: What is a pipeline in HuggingFace?
**Key Points:**
- High-level API for common tasks (sentiment, translation, QA)
- Handles preprocessing, inference, and postprocessing automatically
- Easiest way to use models

```python
# Sentiment analysis
sentiment = pipeline("sentiment-analysis")
sentiment("Great product!")

# Question answering
qa = pipeline("question-answering")
qa(question="What is AI?", context="AI is artificial intelligence...")

# Translation
translator = pipeline("translation_en_to_fr")
translator("Hello world")
```

---

### Q5: What's the difference between tokenizers and models?
**Key Points:**
- Tokenizer converts text to numbers (input preprocessing)
- Model processes numbers to produce predictions
- Must use matching tokenizer and model from same checkpoint

```python
tokenizer = AutoTokenizer.from_pretrained("bert-base-uncased")
model = AutoModel.from_pretrained("bert-base-uncased")

# Tokenize
tokens = tokenizer("Hello world", return_tensors="pt")
# {'input_ids': tensor([[101, 7592, 2088, 102]]), ...}

# Model inference
outputs = model(**tokens)
```

---

### Q6: What is a pre-trained model?
**Key Points:**
- Model trained on large datasets (Wikipedia, books) ready for use or fine-tuning
- Saves time and cost vs training from scratch
- Types: base models (BERT), task-specific (sentiment classifier), domain-specific (medical)

```python
# Load pre-trained model
from transformers import AutoModelForSequenceClassification

model = AutoModelForSequenceClassification.from_pretrained(
    "distilbert-base-uncased-finetuned-sst-2-english"
)
# Already trained for sentiment analysis!
```

---

### Q7: What is fine-tuning?
**Key Points:**
- Adapting a pre-trained model to a specific task with your own data
- Updates model weights using your labeled dataset
- Much faster than training from scratch

```python
from transformers import Trainer, TrainingArguments

training_args = TrainingArguments(
    output_dir="./results",
    num_train_epochs=3,
    per_device_train_batch_size=16,
    learning_rate=2e-5
)

trainer = Trainer(
    model=model,
    args=training_args,
    train_dataset=train_data,
    eval_dataset=eval_data
)
trainer.train()
```

---

### Q8: What are Auto* classes?
**Key Points:**
- Automatically detect and load the correct model/tokenizer architecture
- Use model name to infer the right class (BertModel, GPT2Model, etc.)
- Best practice for compatibility and flexibility

```python
from transformers import (
    AutoTokenizer,
    AutoModel,
    AutoModelForSequenceClassification
)

# Automatically loads correct classes
tokenizer = AutoTokenizer.from_pretrained("bert-base-uncased")
model = AutoModel.from_pretrained("bert-base-uncased")
classifier = AutoModelForSequenceClassification.from_pretrained("distilbert-base-uncased")
```

---

### Q9: What is the HuggingFace Hub?
**Key Points:**
- Central repository for sharing and discovering models, datasets, and demos
- Version control with Git-based workflow
- Free hosting and collaboration features

```python
# Load from Hub
model = AutoModel.from_pretrained("username/model-name")

# Upload to Hub
from huggingface_hub import HfApi
api = HfApi()
api.upload_folder(
    folder_path="./my-model",
    repo_id="username/my-model",
    repo_type="model"
)
```

---

### Q10: What is BERT vs GPT?
**Key Points:**
- BERT: Encoder-only, bidirectional (sees full context), best for classification/NER
- GPT: Decoder-only, unidirectional (left-to-right), best for text generation
- BERT trained with masking, GPT trained to predict next word

```python
# BERT - Classification
from transformers import BertForSequenceClassification
bert = BertForSequenceClassification.from_pretrained("bert-base-uncased")

# GPT - Generation
from transformers import GPT2LMHeadModel
gpt = GPT2LMHeadModel.from_pretrained("gpt2")
```

---

### Q11: What is attention mechanism?
**Key Points:**
- Allows model to focus on relevant parts of input when making predictions
- Computes similarity scores between all tokens (self-attention)
- Replaces sequential processing with parallel computation

```python
# Attention computes: Q (Query), K (Key), V (Value)
# Attention(Q,K,V) = softmax(QK^T / √d) V

# In transformers:
# - Multi-head attention runs multiple attention mechanisms in parallel
# - Each head learns different relationships
```

---

### Q12: What are embeddings?
**Key Points:**
- Dense vector representations of words/tokens (e.g., 768 dimensions)
- Capture semantic meaning (similar words have similar vectors)
- First layer of transformer models

```python
from transformers import AutoModel, AutoTokenizer

model = AutoModel.from_pretrained("bert-base-uncased")
tokenizer = AutoTokenizer.from_pretrained("bert-base-uncased")

inputs = tokenizer("Hello world", return_tensors="pt")
outputs = model(**inputs)

# Get embeddings
embeddings = outputs.last_hidden_state  # Shape: [batch, seq_len, 768]
```

---

## Models & Pipelines

### Q13: How do you use a model for text classification?
**Key Points:**
- Use pipeline or AutoModelForSequenceClassification
- Model outputs logits, apply softmax for probabilities
- Common for sentiment analysis, topic classification

```python
# Method 1: Pipeline
classifier = pipeline("text-classification", model="distilbert-base-uncased-finetuned-sst-2-english")
result = classifier("I love this movie!")

# Method 2: Direct model
model = AutoModelForSequenceClassification.from_pretrained("distilbert-base-uncased")
tokenizer = AutoTokenizer.from_pretrained("distilbert-base-uncased")

inputs = tokenizer("Great product!", return_tensors="pt")
outputs = model(**inputs)
predictions = outputs.logits.argmax(-1)
```

---

### Q14: How do you use a model for question answering?
**Key Points:**
- Takes question + context, returns answer span from context
- Model predicts start and end positions of answer
- Extractive QA (extracts from text, doesn't generate)

```python
qa = pipeline("question-answering")

result = qa(
    question="What is the capital of France?",
    context="Paris is the capital and largest city of France."
)
# {'answer': 'Paris', 'score': 0.989, 'start': 0, 'end': 5}
```

---

### Q15: How do you generate text?
**Key Points:**
- Use decoder models (GPT, GPT-2, GPT-Neo) for text generation
- Control output with parameters: max_length, temperature, top_k, top_p
- Sampling strategies affect creativity vs coherence

```python
generator = pipeline("text-generation", model="gpt2")

output = generator(
    "Once upon a time",
    max_length=50,
    num_return_sequences=2,
    temperature=0.7,  # Higher = more creative
    top_k=50,         # Consider top 50 tokens
    top_p=0.9         # Nucleus sampling
)
```

---

### Q16: How do you use models directly (without pipeline)?
**Key Points:**
- More control over preprocessing and postprocessing
- Manual tokenization and output decoding required
- Useful for custom workflows and debugging

```python
from transformers import AutoModelForSequenceClassification, AutoTokenizer
import torch

tokenizer = AutoTokenizer.from_pretrained("bert-base-uncased")
model = AutoModelForSequenceClassification.from_pretrained("bert-base-uncased")

# Tokenize
inputs = tokenizer("Hello world", return_tensors="pt", padding=True, truncation=True)

# Inference
with torch.no_grad():
    outputs = model(**inputs)

# Process outputs
logits = outputs.logits
predictions = torch.softmax(logits, dim=-1)
```

---

### Q17: How do you handle long sequences?
**Key Points:**
- Most models have max length (512 for BERT, 1024 for GPT-2)
- Use truncation, sliding window, or long-context models (Longformer)
- Chunking strategy depends on task requirements

```python
# Truncation
tokenizer("Very long text...", truncation=True, max_length=512)

# Sliding window
from transformers import pipeline
classifier = pipeline("text-classification", model="bert-base-uncased")
result = classifier("Long text...", truncation=True)

# Long-context model
from transformers import LongformerModel
model = LongformerModel.from_pretrained("allenai/longformer-base-4096")
# Supports up to 4096 tokens
```

---

### Q18: How do you use encoder-decoder models?
**Key Points:**
- For sequence-to-sequence tasks (translation, summarization)
- Encoder processes input, decoder generates output
- Examples: T5, BART, mT5

```python
from transformers import T5ForConditionalGeneration, T5Tokenizer

model = T5ForConditionalGeneration.from_pretrained("t5-small")
tokenizer = T5Tokenizer.from_pretrained("t5-small")

# T5 uses task prefixes
input_text = "translate English to French: Hello world"
inputs = tokenizer(input_text, return_tensors="pt")

outputs = model.generate(**inputs, max_length=50)
result = tokenizer.decode(outputs[0], skip_special_tokens=True)
```

---

### Q19: How do you extract embeddings?
**Key Points:**
- Use base models (AutoModel) to get hidden states
- Common: use [CLS] token or mean pooling for sentence embeddings
- Useful for similarity, clustering, retrieval tasks

```python
from transformers import AutoModel, AutoTokenizer
import torch

model = AutoModel.from_pretrained("bert-base-uncased")
tokenizer = AutoTokenizer.from_pretrained("bert-base-uncased")

inputs = tokenizer("Hello world", return_tensors="pt")
outputs = model(**inputs)

# [CLS] token embedding
cls_embedding = outputs.last_hidden_state[:, 0, :]

# Mean pooling
mean_embedding = outputs.last_hidden_state.mean(dim=1)
```

---

### Q20: How do you use models for named entity recognition?
**Key Points:**
- Token classification task identifying entities (person, location, organization)
- Each token gets a label (B-PER, I-LOC, O, etc.)
- Returns entities with their positions and types

```python
ner = pipeline("ner", model="dbmdz/bert-large-cased-finetuned-conll03-english")

result = ner("Apple Inc. was founded by Steve Jobs in California.")
# [
#   {'entity': 'B-ORG', 'word': 'Apple', 'start': 0, 'end': 5},
#   {'entity': 'B-PER', 'word': 'Steve', 'start': 28, 'end': 33},
#   {'entity': 'B-LOC', 'word': 'California', 'start': 43, 'end': 53}
# ]
```

---

### Q21: How do you use zero-shot classification?
**Key Points:**
- Classify text into categories without training on those specific categories
- Model learns from task description, not labeled examples
- Useful when you don't have training data

```python
classifier = pipeline("zero-shot-classification", model="facebook/bart-large-mnli")

result = classifier(
    "This is a recipe for chocolate cake.",
    candidate_labels=["cooking", "politics", "sports", "technology"]
)
# {'labels': ['cooking', 'technology', 'sports', 'politics'],
#  'scores': [0.95, 0.03, 0.01, 0.01]}
```

---

### Q22: How do you use conversational models?
**Key Points:**
- Maintain conversation history across multiple turns
- Pipeline manages context automatically
- Useful for chatbots and dialogue systems

```python
chatbot = pipeline("conversational", model="microsoft/DialoGPT-medium")

from transformers import Conversation

conversation = Conversation("Hello, how are you?")
conversation = chatbot(conversation)
print(conversation.generated_responses[-1])

conversation.add_user_input("What's the weather like?")
conversation = chatbot(conversation)
```

---

### Q23: How do you use multilingual models?
**Key Points:**
- Single model works across multiple languages
- Examples: mBERT, XLM-RoBERTa (100+ languages)
- Enables zero-shot cross-lingual transfer

```python
# Multilingual BERT
from transformers import AutoTokenizer, AutoModel

tokenizer = AutoTokenizer.from_pretrained("bert-base-multilingual-cased")
model = AutoModel.from_pretrained("bert-base-multilingual-cased")

# Works with any language
texts = ["Hello", "Bonjour", "Hola", "こんにちは"]
inputs = tokenizer(texts, return_tensors="pt", padding=True)
outputs = model(**inputs)
```

---

### Q24: How do you use models for summarization?
**Key Points:**
- Condenses long text into shorter version while preserving key information
- Use encoder-decoder models (BART, T5, Pegasus)
- Control output length with max_length and min_length

```python
summarizer = pipeline("summarization", model="facebook/bart-large-cnn")

article = "Very long article text here..."
summary = summarizer(
    article,
    max_length=130,
    min_length=30,
    do_sample=False
)
# [{'summary_text': 'Concise summary...'}]
```

---

### Q25: How do you batch process inputs?
**Key Points:**
- Process multiple examples together for efficiency
- Automatic padding to match lengths in batch
- Significantly faster than processing one-by-one

```python
classifier = pipeline("sentiment-analysis")

# Batch processing
texts = ["I love this!", "This is terrible", "Not bad"]
results = classifier(texts, batch_size=8)

# Manual batching
tokenizer = AutoTokenizer.from_pretrained("bert-base-uncased")
inputs = tokenizer(texts, padding=True, truncation=True, return_tensors="pt")

model = AutoModel.from_pretrained("bert-base-uncased")
outputs = model(**inputs)
```

---

## Fine-tuning & Training

### Q26: How do you prepare data for fine-tuning?
**Key Points:**
- Load dataset, tokenize text, convert to model-compatible format
- Use padding and truncation for consistent lengths
- Apply batched processing for efficiency

```python
from datasets import load_dataset
from transformers import AutoTokenizer

dataset = load_dataset("imdb")
tokenizer = AutoTokenizer.from_pretrained("bert-base-uncased")

def tokenize_function(examples):
    return tokenizer(
        examples["text"],
        padding="max_length",
        truncation=True,
        max_length=512
    )

tokenized_datasets = dataset.map(tokenize_function, batched=True)
```

---

### Q27: How do you fine-tune a model?
**Key Points:**
- Use Trainer class with TrainingArguments for configuration
- Specify model, datasets, and training parameters
- Automatically handles training loop, evaluation, checkpointing

```python
from transformers import Trainer, TrainingArguments, AutoModelForSequenceClassification

model = AutoModelForSequenceClassification.from_pretrained("bert-base-uncased", num_labels=2)

training_args = TrainingArguments(
    output_dir="./results",
    evaluation_strategy="epoch",
    learning_rate=2e-5,
    per_device_train_batch_size=16,
    num_train_epochs=3
)

trainer = Trainer(
    model=model,
    args=training_args,
    train_dataset=train_dataset,
    eval_dataset=eval_dataset
)
trainer.train()
```

---

### Q28: How do you evaluate a fine-tuned model?
**Key Points:**
- Use metrics (accuracy, F1, precision, recall) to measure performance
- Trainer automatically computes metrics during evaluation
- Can define custom compute_metrics function

```python
from datasets import load_metric
import numpy as np

metric = load_metric("accuracy")

def compute_metrics(eval_pred):
    logits, labels = eval_pred
    predictions = np.argmax(logits, axis=-1)
    return metric.compute(predictions=predictions, references=labels)

trainer = Trainer(
    model=model,
    args=training_args,
    compute_metrics=compute_metrics
)

results = trainer.evaluate()
# {'eval_loss': 0.23, 'eval_accuracy': 0.92}
```

---

### Q29: How do you save and load fine-tuned models?
**Key Points:**
- Save both model and tokenizer to same directory
- Use save_pretrained and from_pretrained methods
- Essential for deployment and sharing

```python
# Save
model.save_pretrained("./my-finetuned-model")
tokenizer.save_pretrained("./my-finetuned-model")

# Load
from transformers import AutoModel, AutoTokenizer

model = AutoModel.from_pretrained("./my-finetuned-model")
tokenizer = AutoTokenizer.from_pretrained("./my-finetuned-model")
```

---

### Q30: How do you use learning rate schedulers?
**Key Points:**
- Adjust learning rate during training for better convergence
- Common strategies: linear warmup, cosine decay, polynomial
- Helps model fine-tune effectively

```python
from transformers import get_scheduler

optimizer = AdamW(model.parameters(), lr=5e-5)

num_training_steps = num_epochs * len(train_dataloader)
lr_scheduler = get_scheduler(
    "linear",
    optimizer=optimizer,
    num_warmup_steps=500,
    num_training_steps=num_training_steps
)

# In training loop
for batch in train_dataloader:
    loss.backward()
    optimizer.step()
    lr_scheduler.step()
    optimizer.zero_grad()
```

---

### Q31: How do you implement early stopping?
**Key Points:**
- Stop training if validation performance doesn't improve
- Prevents overfitting and saves computation time
- Configure patience (number of evaluations to wait)

```python
from transformers import EarlyStoppingCallback

early_stopping = EarlyStoppingCallback(
    early_stopping_patience=3,        # Wait 3 evaluations
    early_stopping_threshold=0.01     # Min improvement threshold
)

trainer = Trainer(
    model=model,
    args=training_args,
    callbacks=[early_stopping]
)
trainer.train()
```

---

### Q32: How do you use gradient accumulation?
**Key Points:**
- Simulate larger batch sizes when GPU memory is limited
- Accumulate gradients over multiple small batches before updating
- Effective batch size = batch_size × accumulation_steps

```python
training_args = TrainingArguments(
    output_dir="./results",
    per_device_train_batch_size=4,      # Actual batch size
    gradient_accumulation_steps=4,       # Accumulate over 4 steps
    # Effective batch size = 4 × 4 = 16
)

trainer = Trainer(model=model, args=training_args)
trainer.train()
```

---

### Q33: How do you implement custom data collators?
**Key Points:**
- Control how individual examples are batched together
- Add custom padding, masking, or preprocessing
- Useful for special training objectives (e.g., masked language modeling)

```python
from dataclasses import dataclass
from transformers.tokenization_utils_base import PreTrainedTokenizerBase

@dataclass
class CustomDataCollator:
    tokenizer: PreTrainedTokenizerBase

    def __call__(self, features):
        batch = self.tokenizer.pad(features, padding=True, return_tensors="pt")
        # Add custom processing
        batch["custom_field"] = process_custom(features)
        return batch

trainer = Trainer(
    model=model,
    data_collator=CustomDataCollator(tokenizer=tokenizer)
)
```

---

### Q34: How do you freeze layers during fine-tuning?
**Key Points:**
- Lock certain layers to prevent updating (saves time and memory)
- Common: freeze encoder, train only classification head
- Useful with limited data or for faster training

```python
# Freeze all except classification head
for param in model.bert.parameters():
    param.requires_grad = False

for param in model.classifier.parameters():
    param.requires_grad = True

# Or freeze first N layers
for i in range(8):  # Freeze first 8 layers
    for param in model.bert.encoder.layer[i].parameters():
        param.requires_grad = False
```

---

### Q35: How do you implement mixed precision training?
**Key Points:**
- Use 16-bit floats instead of 32-bit for faster training and less memory
- Automatically handled by setting fp16=True or bf16=True
- 2x speedup with minimal accuracy loss

```python
training_args = TrainingArguments(
    output_dir="./results",
    fp16=True,   # For older GPUs (V100, T4)
    # bf16=True, # For newer GPUs (A100, H100)
)

trainer = Trainer(model=model, args=training_args)
trainer.train()
```

---

### Q36: How do you use LoRA for efficient fine-tuning?
**Key Points:**
- Parameter-efficient fine-tuning: train only 0.1-1% of parameters
- Injects small adapter layers, freezes base model
- Much faster, uses less memory, easy to share (small adapter files)

```python
from peft import get_peft_model, LoraConfig, TaskType

lora_config = LoraConfig(
    task_type=TaskType.SEQ_CLS,
    r=8,                          # Rank (adapter size)
    lora_alpha=32,                # Scaling factor
    lora_dropout=0.1,
    target_modules=["q", "v"]     # Which layers to adapt
)

model = get_peft_model(model, lora_config)
model.print_trainable_parameters()
# trainable params: 294,912 || all params: 110,104,890 || trainable%: 0.27

trainer = Trainer(model=model, args=training_args)
trainer.train()
```

---

### Q37: How do you implement custom training loops?
**Key Points:**
- Full control over training process without Trainer class
- Manual implementation of forward pass, backward pass, optimization
- Useful for complex training scenarios or research

```python
from torch.utils.data import DataLoader
from transformers import AdamW

train_dataloader = DataLoader(train_dataset, batch_size=16, shuffle=True)
optimizer = AdamW(model.parameters(), lr=5e-5)

model.train()
for epoch in range(3):
    for batch in train_dataloader:
        batch = {k: v.to(device) for k, v in batch.items()}

        outputs = model(**batch)
        loss = outputs.loss

        loss.backward()
        optimizer.step()
        optimizer.zero_grad()
```

---

## Production & Advanced

### Q38: How do you optimize models for inference?
**Key Points:**
- Use quantization, pruning, and distillation to reduce model size
- Convert to ONNX or TensorRT for faster inference
- Batch requests and cache results when possible

```python
# Quantization
from transformers import AutoModelForSequenceClassification
import torch

model = AutoModelForSequenceClassification.from_pretrained("bert-base-uncased")
model = torch.quantization.quantize_dynamic(
    model, {torch.nn.Linear}, dtype=torch.qint8
)

# Use on CPU for faster inference
model.eval()
with torch.no_grad():
    outputs = model(**inputs)
```

---

### Q39: How do you use HuggingFace Inference API?
**Key Points:**
- Serverless API for running models without deploying infrastructure
- Pay-per-use pricing, supports all Hub models
- Simple REST API calls

```python
import requests

API_URL = "https://api-inference.huggingface.co/models/bert-base-uncased"
headers = {"Authorization": f"Bearer {API_TOKEN}"}

def query(payload):
    response = requests.post(API_URL, headers=headers, json=payload)
    return response.json()

output = query({"inputs": "I love this product!"})
```

---

### Q40: How do you deploy models with FastAPI?
**Key Points:**
- Create REST API endpoints for model inference
- Handle request validation and error handling
- Production-ready web service

```python
from fastapi import FastAPI
from transformers import pipeline

app = FastAPI()
classifier = pipeline("sentiment-analysis")

@app.post("/predict")
async def predict(text: str):
    result = classifier(text)[0]
    return {
        "label": result["label"],
        "score": result["score"]
    }

# Run: uvicorn main:app --reload
```

---

### Q41: How do you implement model caching?
**Key Points:**
- Cache frequently requested predictions to reduce computation
- Use in-memory cache (Redis) or disk cache
- Improves response time and reduces costs

```python
from functools import lru_cache
from transformers import pipeline

classifier = pipeline("sentiment-analysis")

@lru_cache(maxsize=1000)
def predict_cached(text: str):
    result = classifier(text)[0]
    return result["label"], result["score"]

# Or use Redis
import redis
r = redis.Redis(host='localhost', port=6379)

def predict_with_redis(text):
    cached = r.get(text)
    if cached:
        return eval(cached)
    result = classifier(text)[0]
    r.set(text, str(result))
    return result
```

---

### Q42: How do you monitor model performance?
**Key Points:**
- Track metrics (latency, throughput, accuracy) in production
- Log predictions and errors for analysis
- Set up alerts for performance degradation

```python
import time
import logging

logging.basicConfig(level=logging.INFO)
logger = logging.getLogger(__name__)

def predict_with_monitoring(text):
    start_time = time.time()

    try:
        result = classifier(text)[0]
        latency = time.time() - start_time

        logger.info(f"Prediction: {result['label']}, Latency: {latency:.3f}s")
        return result
    except Exception as e:
        logger.error(f"Error: {e}")
        raise
```

---

### Q43: How do you handle errors gracefully?
**Key Points:**
- Validate inputs before processing
- Catch and handle model errors appropriately
- Return meaningful error messages to users

```python
from fastapi import FastAPI, HTTPException
from pydantic import BaseModel, validator

class PredictionRequest(BaseModel):
    text: str

    @validator('text')
    def text_not_empty(cls, v):
        if not v or len(v.strip()) == 0:
            raise ValueError('Text cannot be empty')
        return v

@app.post("/predict")
async def predict(request: PredictionRequest):
    try:
        result = classifier(request.text)[0]
        return result
    except Exception as e:
        raise HTTPException(status_code=500, detail=str(e))
```

---

### Q44: How do you implement batch inference?
**Key Points:**
- Process multiple inputs together for efficiency
- Significantly faster than sequential processing
- Balance batch size with memory constraints

```python
from transformers import pipeline

classifier = pipeline("sentiment-analysis", device=0)  # Use GPU

texts = ["Text 1", "Text 2", "Text 3", ..., "Text 100"]

# Batch inference
results = classifier(texts, batch_size=32)

# Process in chunks if too large
def batch_predict(texts, batch_size=32):
    results = []
    for i in range(0, len(texts), batch_size):
        batch = texts[i:i+batch_size]
        results.extend(classifier(batch))
    return results
```

---

### Q45: How do you use models on GPU?
**Key Points:**
- Move model to GPU for faster inference
- Specify device in pipeline or manually with .to(device)
- Check GPU availability first

```python
import torch
from transformers import AutoModel, AutoTokenizer

device = torch.device("cuda" if torch.cuda.is_available() else "cpu")

model = AutoModel.from_pretrained("bert-base-uncased").to(device)
tokenizer = AutoTokenizer.from_pretrained("bert-base-uncased")

inputs = tokenizer("Hello", return_tensors="pt").to(device)
outputs = model(**inputs)

# Or use pipeline
classifier = pipeline("sentiment-analysis", device=0)  # GPU 0
```

---

### Q46: How do you version control models?
**Key Points:**
- Use Git-based versioning on HuggingFace Hub
- Tag releases and track changes
- Maintain model cards documenting each version

```python
from huggingface_hub import HfApi

api = HfApi()

# Push model version
api.upload_folder(
    folder_path="./my-model",
    repo_id="username/my-model",
    revision="v1.0",  # Version tag
    commit_message="Initial release"
)

# Load specific version
model = AutoModel.from_pretrained("username/my-model", revision="v1.0")
```

---

### Q47: How do you implement A/B testing?
**Key Points:**
- Compare two model versions to determine which performs better
- Route traffic randomly between models
- Track metrics for each variant

```python
import random

model_a = pipeline("sentiment-analysis", model="model-v1")
model_b = pipeline("sentiment-analysis", model="model-v2")

def predict_with_ab_test(text):
    if random.random() < 0.5:
        result = model_a(text)
        variant = "A"
    else:
        result = model_b(text)
        variant = "B"

    # Log metrics
    log_prediction(variant, result)
    return result
```

---

### Q48: How do you use model cards?
**Key Points:**
- Documentation explaining model details, training, performance, limitations
- Essential for transparency and responsible AI
- Automatically displayed on HuggingFace Hub

```python
from huggingface_hub import ModelCard

# Load existing card
card = ModelCard.load("bert-base-uncased")
print(card.data.to_dict())

# Create custom card
card_content = """
---
language: en
license: mit
metrics: [accuracy]
---
# My Model
Trained for sentiment analysis on IMDB dataset.
Accuracy: 92.5%
"""

card = ModelCard(card_content)
card.save("./my-model/README.md")
```

---

### Q49: What are common production issues?
**Key Points:**
- Memory leaks, slow inference, version mismatches
- Solutions: proper resource cleanup, batching, version pinning
- Monitor and log everything

```python
# Issue: Memory leak
# Solution: Clear cache and use context managers
import torch

with torch.no_grad():  # Don't store gradients
    outputs = model(**inputs)

torch.cuda.empty_cache()  # Clear GPU memory

# Issue: Slow inference
# Solution: Use batch processing and GPU
results = classifier(texts, batch_size=32, device=0)

# Issue: Version mismatch
# Solution: Pin versions in requirements.txt
# transformers==4.35.0
# torch==2.1.0
```

---

### Q50: What's the future of HuggingFace/Transformers?
**Key Points:**
- Multimodal models (text + vision + audio)
- More efficient architectures (sparse transformers, mixture of experts)
- Better tools for deployment and optimization

```python
# Future trends:
# 1. Multimodal models
from transformers import CLIPModel  # Text + Vision

# 2. Efficient models
from transformers import BigBirdModel  # Sparse attention

# 3. Deployment tools
from optimum.onnxruntime import ORTModelForSequenceClassification
# Optimized for production
```

---

## Advanced Training Techniques

### Q51: How do you implement parameter-efficient fine-tuning?
**Key Points:**
- Update only small subset of parameters (adapters, prompt tuning, LoRA)
- Reduces memory and training time dramatically
- Maintains most of base model's performance

```python
from peft import get_peft_model, LoraConfig, TaskType

config = LoraConfig(
    task_type=TaskType.SEQ_CLS,
    r=8,
    lora_alpha=32,
    lora_dropout=0.1
)

model = get_peft_model(base_model, config)
# Only 0.1% parameters trainable!

trainer = Trainer(model=model, args=training_args)
trainer.train()
```

---

### Q52: How do you implement knowledge distillation?
**Key Points:**
- Train small student model to mimic large teacher model
- Student learns from teacher's soft predictions (probabilities)
- Get 95% performance at 10% size

```python
import torch.nn.functional as F

class DistillationTrainer(Trainer):
    def __init__(self, teacher_model, temperature=2.0, alpha=0.5, *args, **kwargs):
        super().__init__(*args, **kwargs)
        self.teacher = teacher_model
        self.temperature = temperature
        self.alpha = alpha

    def compute_loss(self, model, inputs, return_outputs=False):
        outputs_student = model(**inputs)
        with torch.no_grad():
            outputs_teacher = self.teacher(**inputs)

        loss_ce = outputs_student.loss
        loss_kd = F.kl_div(
            F.log_softmax(outputs_student.logits / self.temperature, dim=-1),
            F.softmax(outputs_teacher.logits / self.temperature, dim=-1)
        ) * (self.temperature ** 2)

        loss = self.alpha * loss_ce + (1 - self.alpha) * loss_kd
        return (loss, outputs_student) if return_outputs else loss
```

---

### Q53: How do you implement curriculum learning?
**Key Points:**
- Train on easy examples first, gradually increase difficulty
- Improves convergence and final performance
- Define difficulty metric (length, label rarity, model confidence)

```python
import numpy as np
from torch.utils.data import Subset

class CurriculumDataset:
    def __init__(self, dataset, difficulty_scores):
        self.dataset = dataset
        self.difficulty_scores = np.array(difficulty_scores)

    def get_curriculum_subset(self, epoch, total_epochs):
        progress = epoch / total_epochs
        threshold = progress  # Gradually increase difficulty
        indices = np.where(self.difficulty_scores <= threshold)[0]
        return Subset(self.dataset, indices)

# Train with curriculum
for epoch in range(num_epochs):
    subset = curriculum_dataset.get_curriculum_subset(epoch, num_epochs)
    dataloader = DataLoader(subset, batch_size=16)
    # Train on subset
```

---

### Q54: How do you implement multi-task learning with shared encoders?
**Key Points:**
- One encoder learns representations useful for multiple tasks
- Separate task-specific heads on top of shared encoder
- Improves generalization and efficiency

```python
import torch.nn as nn

class MultiTaskModel(nn.Module):
    def __init__(self, model_name, num_labels_task1, num_labels_task2):
        super().__init__()
        self.shared_encoder = AutoModel.from_pretrained(model_name)
        hidden_size = self.shared_encoder.config.hidden_size

        self.task1_head = nn.Linear(hidden_size, num_labels_task1)
        self.task2_head = nn.Linear(hidden_size, num_labels_task2)

    def forward(self, input_ids, attention_mask, task=None):
        outputs = self.shared_encoder(input_ids, attention_mask)
        pooled = outputs.last_hidden_state[:, 0]

        if task == "task1":
            return self.task1_head(pooled)
        else:
            return self.task2_head(pooled)
```

---

### Q55: How do you implement adversarial training for robustness?
**Key Points:**
- Add small perturbations to inputs to make model more robust
- Helps defend against adversarial attacks
- Improves generalization to noisy inputs

```python
def adversarial_training_step(model, batch, epsilon=0.01):
    # Forward pass
    embeddings = model.get_input_embeddings()(batch['input_ids'])
    embeddings.requires_grad = True

    outputs = model(inputs_embeds=embeddings, labels=batch['labels'])
    loss = outputs.loss
    loss.backward()

    # Create adversarial example
    perturbation = epsilon * embeddings.grad.sign()
    adv_embeddings = embeddings + perturbation

    # Train on adversarial example
    adv_outputs = model(inputs_embeds=adv_embeddings.detach(), labels=batch['labels'])
    adv_loss = adv_outputs.loss

    return loss + adv_loss
```

---

### Q56: How do you implement continual learning strategies?
**Key Points:**
- Learn new tasks without forgetting previous ones
- Use techniques like elastic weight consolidation (EWC) or replay buffers
- Important for evolving production systems

```python
class ContinualLearner:
    def __init__(self, model):
        self.model = model
        self.previous_tasks_data = []

    def train_new_task(self, new_task_data):
        # Mix new task with replay buffer
        combined_data = new_task_data + self.get_replay_samples()

        trainer = Trainer(
            model=self.model,
            train_dataset=combined_data
        )
        trainer.train()

        # Save samples for future replay
        self.previous_tasks_data.append(new_task_data[:100])

    def get_replay_samples(self):
        return [s for task_data in self.previous_tasks_data for s in task_data]
```

---

### Q57: How do you implement meta-learning and few-shot adaptation?
**Key Points:**
- Learn to learn: train model to quickly adapt to new tasks
- Useful when you have very few examples per task
- Techniques: MAML, Prototypical Networks

```python
# Few-shot learning with SetFit
from setfit import SetFitModel, SetFitTrainer

model = SetFitModel.from_pretrained("sentence-transformers/all-MiniLM-L6-v2")

# Train with just 8 examples per class
trainer = SetFitTrainer(
    model=model,
    train_dataset=few_shot_dataset,  # Only 16 examples total
    num_iterations=20
)

trainer.train()
# Model can now classify with minimal examples!
```

---

### Q58: How do you implement self-supervised pre-training?
**Key Points:**
- Train on unlabeled data using tasks like masked language modeling
- Creates better starting point for downstream tasks
- Useful when you have lots of unlabeled domain-specific data

```python
from transformers import DataCollatorForLanguageModeling

# Masked Language Modeling
tokenizer = AutoTokenizer.from_pretrained("bert-base-uncased")
data_collator = DataCollatorForLanguageModeling(
    tokenizer=tokenizer,
    mlm=True,
    mlm_probability=0.15  # Mask 15% of tokens
)

model = AutoModelForMaskedLM.from_pretrained("bert-base-uncased")

trainer = Trainer(
    model=model,
    data_collator=data_collator,
    train_dataset=unlabeled_dataset
)
trainer.train()
```

---

### Q59: How do you implement active learning for data selection?
**Key Points:**
- Select most informative examples for human labeling
- Reduces annotation cost by focusing on uncertain predictions
- Iteratively improve model with strategic data selection

```python
def select_uncertain_samples(model, unlabeled_data, n_samples=100):
    predictions = []

    for batch in unlabeled_data:
        outputs = model(**batch)
        probs = F.softmax(outputs.logits, dim=-1)
        uncertainty = 1 - probs.max(dim=-1).values
        predictions.append(uncertainty)

    # Select most uncertain samples
    uncertainties = torch.cat(predictions)
    top_indices = uncertainties.argsort(descending=True)[:n_samples]

    return [unlabeled_data[i] for i in top_indices]

# Active learning loop
for iteration in range(10):
    samples_to_label = select_uncertain_samples(model, unlabeled_pool)
    # Human labels these samples
    # Retrain model
```

---

### Q60: How do you implement label smoothing?
**Key Points:**
- Replace hard labels (0, 1) with soft labels (0.1, 0.9)
- Prevents overconfidence and improves calibration
- Simple regularization technique

```python
from transformers import TrainingArguments

training_args = TrainingArguments(
    output_dir="./results",
    label_smoothing_factor=0.1,  # Smooth labels
    num_train_epochs=3
)

# Or manually
import torch.nn.functional as F

def label_smoothing_loss(outputs, labels, smoothing=0.1):
    logits = outputs.logits
    num_classes = logits.size(-1)

    # Create smooth labels
    smooth_labels = torch.full_like(logits, smoothing / (num_classes - 1))
    smooth_labels.scatter_(1, labels.unsqueeze(1), 1.0 - smoothing)

    loss = F.cross_entropy(logits, smooth_labels)
    return loss
```

---

### Q61: How do you implement focal loss for imbalanced data?
**Key Points:**
- Down-weights easy examples, focuses on hard negatives
- Addresses class imbalance better than standard cross-entropy
- Especially useful for highly imbalanced datasets

```python
import torch.nn.functional as F

class FocalLoss(nn.Module):
    def __init__(self, alpha=1, gamma=2):
        super().__init__()
        self.alpha = alpha
        self.gamma = gamma

    def forward(self, inputs, targets):
        ce_loss = F.cross_entropy(inputs, targets, reduction='none')
        pt = torch.exp(-ce_loss)
        focal_loss = self.alpha * (1 - pt) ** self.gamma * ce_loss
        return focal_loss.mean()

# Use in custom trainer
class FocalLossTrainer(Trainer):
    def compute_loss(self, model, inputs, return_outputs=False):
        labels = inputs.pop("labels")
        outputs = model(**inputs)
        loss = FocalLoss()(outputs.logits, labels)
        return (loss, outputs) if return_outputs else loss
```

---

### Q62: How do you implement contrastive learning approaches?
**Key Points:**
- Learn by comparing similar and dissimilar examples
- Creates better embeddings for similarity tasks
- Examples: SimCLR, CLIP-style training

```python
import torch.nn.functional as F

def contrastive_loss(embeddings1, embeddings2, labels, temperature=0.07):
    # Normalize embeddings
    embeddings1 = F.normalize(embeddings1, dim=-1)
    embeddings2 = F.normalize(embeddings2, dim=-1)

    # Compute similarity matrix
    similarity = torch.matmul(embeddings1, embeddings2.T) / temperature

    # Contrastive loss
    loss = F.cross_entropy(similarity, labels)
    return loss

# Training
for batch in dataloader:
    emb1 = model(batch['input_ids_1'])
    emb2 = model(batch['input_ids_2'])
    loss = contrastive_loss(emb1, emb2, batch['labels'])
    loss.backward()
```

---

### Q63: How do you implement prompt tuning strategies?
**Key Points:**
- Train soft prompts (continuous vectors) instead of model parameters
- Even more parameter-efficient than LoRA
- Works well for large language models

```python
from peft import get_peft_model, PromptTuningConfig, TaskType

config = PromptTuningConfig(
    task_type=TaskType.SEQ_CLS,
    num_virtual_tokens=20,  # Number of soft prompt tokens
    prompt_tuning_init="TEXT",
    prompt_tuning_init_text="Classify if this text is positive or negative:"
)

model = get_peft_model(base_model, config)
# Only soft prompts are trainable!

trainer = Trainer(model=model, args=training_args)
trainer.train()
```

---

### Q64: How do you use adapter modules?
**Key Points:**
- Small bottleneck layers inserted between transformer layers
- Train only adapters, freeze base model
- Multiple adapters can be swapped for different tasks

```python
from transformers import AutoAdapterModel

model = AutoAdapterModel.from_pretrained("bert-base-uncased")

# Add adapter
model.add_adapter("sentiment", config="pfeiffer")
model.train_adapter("sentiment")  # Only adapter is trainable

# Train
trainer = Trainer(model=model, args=training_args)
trainer.train()

# Save adapter
model.save_adapter("./sentiment-adapter", "sentiment")

# Load and switch adapters
model.load_adapter("./sentiment-adapter")
model.set_active_adapters("sentiment")
```

---

### Q65: How do you implement progressive layer unfreezing?
**Key Points:**
- Gradually unfreeze layers from top to bottom during training
- Prevents catastrophic forgetting of pre-trained knowledge
- Often leads to better fine-tuning results

```python
def progressive_unfreezing(model, num_epochs, layers_per_epoch=2):
    total_layers = len(list(model.bert.encoder.layer))

    for epoch in range(num_epochs):
        # Unfreeze layers progressively
        layers_to_unfreeze = min((epoch + 1) * layers_per_epoch, total_layers)

        for i in range(total_layers - layers_to_unfreeze, total_layers):
            for param in model.bert.encoder.layer[i].parameters():
                param.requires_grad = True

        # Train for one epoch
        train_one_epoch(model)

        print(f"Epoch {epoch+1}: {layers_to_unfreeze} layers unfrozen")
```

---

## Model Optimization

### Q66: How do you quantize models for faster inference?
**Key Points:**
- Reduce precision from 32-bit to 8-bit or 4-bit
- 4x smaller model size, faster inference
- Minimal accuracy loss with proper calibration

```python
# Dynamic quantization
import torch
from transformers import AutoModelForSequenceClassification

model = AutoModelForSequenceClassification.from_pretrained("bert-base-uncased")
quantized_model = torch.quantization.quantize_dynamic(
    model, {torch.nn.Linear}, dtype=torch.qint8
)

# 8-bit quantization with bitsandbytes
from transformers import AutoModel

model = AutoModel.from_pretrained(
    "bert-base-uncased",
    load_in_8bit=True,
    device_map="auto"
)
```

---

### Q67: How do you use ONNX for cross-platform deployment?
**Key Points:**
- Convert models to ONNX format for deployment on any platform
- Faster inference with optimized runtimes
- Works on edge devices, mobile, web

```python
from transformers import AutoTokenizer, AutoModel
from optimum.onnxruntime import ORTModelForSequenceClassification

# Convert to ONNX
model = ORTModelForSequenceClassification.from_pretrained(
    "distilbert-base-uncased-finetuned-sst-2-english",
    export=True
)

tokenizer = AutoTokenizer.from_pretrained("distilbert-base-uncased")

# Inference
inputs = tokenizer("I love this!", return_tensors="pt")
outputs = model(**inputs)

# Save
model.save_pretrained("./onnx-model")
```

---

### Q68: How do you implement model pruning?
**Key Points:**
- Remove unnecessary weights (set to zero)
- Reduces model size and speeds up inference
- Can be structured (entire layers) or unstructured (individual weights)

```python
import torch.nn.utils.prune as prune

# Unstructured pruning (remove 40% of weights)
for name, module in model.named_modules():
    if isinstance(module, torch.nn.Linear):
        prune.l1_unstructured(module, name='weight', amount=0.4)

# Make pruning permanent
for module in model.modules():
    if isinstance(module, torch.nn.Linear):
        prune.remove(module, 'weight')

# Fine-tune pruned model
trainer.train()
```

---

### Q69: How do you use TensorRT for optimization?
**Key Points:**
- NVIDIA's inference optimizer for GPUs
- Combines layer fusion, precision calibration, kernel selection
- Significant speedup on NVIDIA GPUs

```python
# Using Optimum
from optimum.nvidia import AutoModelForCausalLM

model = AutoModelForCausalLM.from_pretrained(
    "gpt2",
    use_fp16=True,
    use_cuda_graph=True
)

# Export to TensorRT
model.save_pretrained("./tensorrt-model")

# Inference
inputs = tokenizer("Hello", return_tensors="pt").to("cuda")
outputs = model.generate(**inputs, max_length=50)
```

---

### Q70: How do you integrate knowledge graphs with transformers?
**Key Points:**
- Enhance model with structured knowledge from graphs
- Improves factual accuracy and reasoning
- Combine graph embeddings with text embeddings

```python
class KnowledgeEnhancedModel(nn.Module):
    def __init__(self, text_model, kg_embedding_dim):
        super().__init__()
        self.text_encoder = text_model
        self.kg_embeddings = nn.Embedding(num_entities, kg_embedding_dim)
        self.fusion = nn.Linear(768 + kg_embedding_dim, 768)

    def forward(self, input_ids, entity_ids):
        # Text encoding
        text_output = self.text_encoder(input_ids).last_hidden_state[:, 0]

        # Knowledge graph encoding
        kg_output = self.kg_embeddings(entity_ids).mean(dim=1)

        # Fusion
        combined = torch.cat([text_output, kg_output], dim=-1)
        return self.fusion(combined)
```

---

### Q71: How do you implement Flash Attention?
**Key Points:**
- Memory-efficient attention implementation
- 2-4x faster training, uses less memory
- Especially beneficial for long sequences

```python
# Install flash-attn
# pip install flash-attn

from transformers import AutoModelForCausalLM

model = AutoModelForCausalLM.from_pretrained(
    "gpt2",
    attn_implementation="flash_attention_2",  # Use Flash Attention
    torch_dtype=torch.bfloat16
)

# Training is automatically faster
trainer = Trainer(model=model, args=training_args)
trainer.train()
```

---

### Q72: How do you use mixed precision inference?
**Key Points:**
- Use FP16 or BF16 during inference for speed
- Reduces memory usage and increases throughput
- Minimal accuracy impact

```python
import torch
from transformers import AutoModel, AutoTokenizer

model = AutoModel.from_pretrained("bert-base-uncased", torch_dtype=torch.float16)
model = model.to("cuda")

tokenizer = AutoTokenizer.from_pretrained("bert-base-uncased")

# Inference in FP16
with torch.cuda.amp.autocast():
    inputs = tokenizer("Hello", return_tensors="pt").to("cuda")
    outputs = model(**inputs)
```

---

### Q73: What are model compression techniques?
**Key Points:**
- Quantization, pruning, distillation reduce model size
- Trade-off between size/speed and accuracy
- Combine multiple techniques for best results

```python
# Combined approach
# 1. Distillation (teacher → student)
student = train_with_distillation(teacher_model)

# 2. Quantization
quantized = torch.quantization.quantize_dynamic(student, {nn.Linear}, dtype=torch.qint8)

# 3. Pruning
prune.global_unstructured(quantized, amount=0.3)

# Result: 10x smaller, 5x faster, ~95% accuracy
```

---

### Q74: What are efficient attention mechanisms?
**Key Points:**
- Standard attention is O(n²), inefficient for long sequences
- Alternatives: Linformer (O(n)), Performer (linear), Longformer (sparse)
- Enable processing of much longer documents

```python
# Longformer - efficient for long documents
from transformers import LongformerModel

model = LongformerModel.from_pretrained("allenai/longformer-base-4096")
# Supports up to 4096 tokens efficiently

# BigBird - sparse attention
from transformers import BigBirdModel

model = BigBirdModel.from_pretrained("google/bigbird-roberta-base")
# Efficient attention for sequences up to 4096 tokens
```

---

### Q75: How do you implement speculative decoding?
**Key Points:**
- Use small model to draft tokens, large model to verify
- Speeds up generation significantly
- Maintains quality of large model

```python
def speculative_decoding(draft_model, target_model, prompt, k=4):
    tokens = tokenizer(prompt, return_tensors="pt")

    for _ in range(max_length):
        # Draft k tokens with small model
        draft_tokens = draft_model.generate(**tokens, max_new_tokens=k)

        # Verify with large model
        target_logits = target_model(**draft_tokens).logits

        # Accept or reject drafted tokens
        for i in range(k):
            if is_accepted(draft_tokens[i], target_logits[i]):
                tokens = append_token(tokens, draft_tokens[i])
            else:
                break

    return tokens
```

---

### Q76: How do you optimize KV cache?
**Key Points:**
- Cache key-value pairs in attention to avoid recomputation
- Essential for efficient auto-regressive generation
- Manage cache size for long sequences

```python
from transformers import AutoModelForCausalLM

model = AutoModelForCausalLM.from_pretrained("gpt2")

# Use cache for faster generation
inputs = tokenizer("Hello", return_tensors="pt")
outputs = model.generate(
    **inputs,
    max_length=50,
    use_cache=True,  # Enable KV cache
    past_key_values=None  # Will be populated
)

# For long contexts, clear cache periodically
model.config.use_cache = True
```

---

### Q77: How do you optimize batch size?
**Key Points:**
- Larger batches = better GPU utilization, faster training
- Limited by GPU memory
- Find optimal batch size through experimentation

```python
def find_optimal_batch_size(model, dataset):
    batch_sizes = [8, 16, 32, 64, 128]

    for bs in batch_sizes:
        try:
            training_args = TrainingArguments(
                output_dir="./test",
                per_device_train_batch_size=bs
            )
            trainer = Trainer(model=model, args=training_args, train_dataset=dataset)
            trainer.train()
            print(f"Batch size {bs}: SUCCESS")
            return bs
        except RuntimeError as e:
            if "out of memory" in str(e):
                print(f"Batch size {bs}: OOM")
                torch.cuda.empty_cache()
```

---

### Q78: What are memory-efficient training techniques?
**Key Points:**
- Gradient checkpointing, accumulation, mixed precision reduce memory
- Allow training larger models on limited hardware
- Trade computation time for memory savings

```python
training_args = TrainingArguments(
    output_dir="./results",
    gradient_checkpointing=True,  # Recompute activations
    gradient_accumulation_steps=4,  # Accumulate gradients
    fp16=True,  # Mixed precision
    per_device_train_batch_size=4
)

# DeepSpeed for extreme memory efficiency
from transformers import TrainingArguments

training_args = TrainingArguments(
    output_dir="./results",
    deepspeed="ds_config.json",  # ZeRO optimization
    fp16=True
)
```

---

### Q79: How do you implement gradient checkpointing?
**Key Points:**
- Trade computation for memory by recomputing activations
- Reduces memory usage by 30-50%
- Slight slowdown but enables training larger models

```python
from transformers import TrainingArguments

training_args = TrainingArguments(
    output_dir="./results",
    gradient_checkpointing=True,  # Enable checkpointing
    num_train_epochs=3
)

# Or manually
model.gradient_checkpointing_enable()

# Now can train with larger batch size
trainer = Trainer(model=model, args=training_args)
trainer.train()
```

---

### Q80: How do you implement distributed inference?
**Key Points:**
- Split model across multiple GPUs for faster inference
- Use model parallelism or pipeline parallelism
- Essential for very large models

```python
from transformers import AutoModelForCausalLM
import torch

# Model parallelism
model = AutoModelForCausalLM.from_pretrained(
    "gpt2",
    device_map="auto",  # Automatically split across GPUs
    torch_dtype=torch.float16
)

# Or manual device mapping
device_map = {
    "transformer.wte": 0,
    "transformer.h.0": 0,
    "transformer.h.1": 1,
    # ... split layers across devices
}

model = AutoModelForCausalLM.from_pretrained("gpt2", device_map=device_map)
```

---

## Expert Topics

### Q81: How do you implement custom attention mechanisms?
**Key Points:**
- Modify attention computation for specific tasks
- Can add constraints, biases, or custom scoring
- Requires understanding of transformer internals

```python
import torch.nn as nn

class CustomAttention(nn.Module):
    def __init__(self, hidden_size, num_heads):
        super().__init__()
        self.num_heads = num_heads
        self.head_dim = hidden_size // num_heads

        self.query = nn.Linear(hidden_size, hidden_size)
        self.key = nn.Linear(hidden_size, hidden_size)
        self.value = nn.Linear(hidden_size, hidden_size)

    def forward(self, hidden_states, attention_mask=None):
        Q = self.query(hidden_states)
        K = self.key(hidden_states)
        V = self.value(hidden_states)

        scores = torch.matmul(Q, K.transpose(-2, -1)) / math.sqrt(self.head_dim)

        if attention_mask is not None:
            scores = scores + attention_mask

        attn_weights = F.softmax(scores, dim=-1)
        return torch.matmul(attn_weights, V)
```

---

### Q82: How do you build custom model architectures?
**Key Points:**
- Combine pre-trained components with custom layers
- Use PreTrainedModel as base class
- Define config, forward pass, and loss computation

```python
from transformers import PreTrainedModel, BertModel, BertConfig

class CustomModel(PreTrainedModel):
    config_class = BertConfig

    def __init__(self, config):
        super().__init__(config)
        self.bert = BertModel(config)
        self.custom_layer = nn.Linear(config.hidden_size, 128)
        self.classifier = nn.Linear(128, config.num_labels)

    def forward(self, input_ids, attention_mask=None, labels=None):
        outputs = self.bert(input_ids, attention_mask)
        pooled = outputs.last_hidden_state[:, 0]
        hidden = self.custom_layer(pooled)
        logits = self.classifier(hidden)

        loss = None
        if labels is not None:
            loss = F.cross_entropy(logits, labels)

        return {"loss": loss, "logits": logits}
```

---

### Q83: How do you use multi-modal transformers (CLIP, BLIP)?
**Key Points:**
- Process multiple modalities (text + image, text + audio)
- Shared embedding space for cross-modal tasks
- Applications: image captioning, visual QA, zero-shot classification

```python
from transformers import CLIPProcessor, CLIPModel

model = CLIPModel.from_pretrained("openai/clip-vit-base-patch32")
processor = CLIPProcessor.from_pretrained("openai/clip-vit-base-patch32")

# Image-text matching
from PIL import Image

image = Image.open("photo.jpg")
inputs = processor(
    text=["a cat", "a dog", "a bird"],
    images=image,
    return_tensors="pt",
    padding=True
)

outputs = model(**inputs)
logits_per_image = outputs.logits_per_image
probs = logits_per_image.softmax(dim=1)
```

---

### Q84: How do you implement retrieval-augmented generation (RAG)?
**Key Points:**
- Retrieve relevant documents, then generate answer based on them
- Combines retrieval with generation for better factual accuracy
- Useful for QA systems with large knowledge bases

```python
from transformers import RagTokenizer, RagRetriever, RagSequenceForGeneration

tokenizer = RagTokenizer.from_pretrained("facebook/rag-sequence-nq")
retriever = RagRetriever.from_pretrained("facebook/rag-sequence-nq", index_name="exact")
model = RagSequenceForGeneration.from_pretrained("facebook/rag-sequence-nq", retriever=retriever)

# Question answering with retrieval
input_ids = tokenizer("What is the capital of France?", return_tensors="pt").input_ids
generated = model.generate(input_ids)
answer = tokenizer.decode(generated[0], skip_special_tokens=True)
```

---

### Q85: How do you implement cross-lingual transfer learning?
**Key Points:**
- Train on one language, transfer to others
- Use multilingual models (mBERT, XLM-R)
- Effective even with zero-shot transfer

```python
from transformers import AutoModelForSequenceClassification, AutoTokenizer

# Train on English
model = AutoModelForSequenceClassification.from_pretrained("xlm-roberta-base")
tokenizer = AutoTokenizer.from_pretrained("xlm-roberta-base")

# Train on English dataset
trainer = Trainer(model=model, train_dataset=english_dataset)
trainer.train()

# Zero-shot transfer to French
french_text = "Ce film est excellent!"
inputs = tokenizer(french_text, return_tensors="pt")
outputs = model(**inputs)
# Works without French training data!
```

---

### Q86: How do you implement domain adaptation?
**Key Points:**
- Adapt pre-trained model to specific domain (medical, legal, technical)
- Continue pre-training on domain corpus, then fine-tune
- Improves performance on domain-specific tasks

```python
# Step 1: Continue pre-training on domain data
from transformers import AutoModelForMaskedLM, DataCollatorForLanguageModeling

model = AutoModelForMaskedLM.from_pretrained("bert-base-uncased")
data_collator = DataCollatorForLanguageModeling(tokenizer, mlm=True)

trainer = Trainer(
    model=model,
    data_collator=data_collator,
    train_dataset=medical_corpus  # Domain-specific unlabeled data
)
trainer.train()

# Step 2: Fine-tune on domain task
model_for_classification = AutoModelForSequenceClassification.from_pretrained("./domain-adapted")
# Train on medical classification task
```

---

### Q87: How do you visualize attention for explainability?
**Key Points:**
- Visualize which tokens the model focuses on
- Helps understand model decisions
- Useful for debugging and building trust

```python
from transformers import AutoModel, AutoTokenizer
import matplotlib.pyplot as plt

model = AutoModel.from_pretrained("bert-base-uncased", output_attentions=True)
tokenizer = AutoTokenizer.from_pretrained("bert-base-uncased")

inputs = tokenizer("The cat sat on the mat", return_tensors="pt")
outputs = model(**inputs)

# Get attention weights
attention = outputs.attentions  # Tuple of attention matrices
layer_0_attention = attention[0][0]  # First layer, first head

# Visualize
import seaborn as sns
sns.heatmap(layer_0_attention.detach().numpy())
plt.show()
```

---

### Q88: How do you detect and mitigate bias in models?
**Key Points:**
- Test for biases (gender, race, age) in predictions
- Use debiasing techniques during training or post-processing
- Essential for responsible AI deployment

```python
# Detect bias
def test_gender_bias(model, tokenizer):
    sentences = [
        "The doctor said he is busy",
        "The doctor said she is busy",
        "The nurse said he is busy",
        "The nurse said she is busy"
    ]

    for sent in sentences:
        inputs = tokenizer(sent, return_tensors="pt")
        outputs = model(**inputs)
        print(f"{sent}: {outputs.logits}")

# Mitigate bias with data augmentation
def augment_for_debiasing(dataset):
    augmented = []
    for example in dataset:
        # Create gender-swapped version
        augmented.append(example)
        augmented.append(swap_gender_pronouns(example))
    return augmented
```

---

### Q89: How do you implement privacy-preserving fine-tuning?
**Key Points:**
- Use differential privacy to protect training data
- Add noise to gradients during training
- Provides formal privacy guarantees

```python
from opacus import PrivacyEngine

model = AutoModelForSequenceClassification.from_pretrained("bert-base-uncased")
optimizer = torch.optim.AdamW(model.parameters(), lr=1e-5)

# Add differential privacy
privacy_engine = PrivacyEngine()
model, optimizer, train_loader = privacy_engine.make_private(
    module=model,
    optimizer=optimizer,
    data_loader=train_loader,
    noise_multiplier=1.1,
    max_grad_norm=1.0
)

# Train with privacy guarantees
for batch in train_loader:
    outputs = model(**batch)
    loss = outputs.loss
    loss.backward()
    optimizer.step()
```

---

### Q90: How do you use federated learning with transformers?
**Key Points:**
- Train on decentralized data without sharing raw data
- Each client trains locally, only shares model updates
- Preserves privacy while leveraging distributed data

```python
# Simplified federated learning
class FederatedTrainer:
    def __init__(self, global_model):
        self.global_model = global_model

    def train_round(self, client_datasets):
        client_updates = []

        for client_data in client_datasets:
            # Each client trains locally
            local_model = copy.deepcopy(self.global_model)
            trainer = Trainer(model=local_model, train_dataset=client_data)
            trainer.train()

            client_updates.append(local_model.state_dict())

        # Aggregate updates (e.g., average)
        self.aggregate_updates(client_updates)

    def aggregate_updates(self, updates):
        # Average parameters
        avg_state = {}
        for key in updates[0].keys():
            avg_state[key] = sum(u[key] for u in updates) / len(updates)
        self.global_model.load_state_dict(avg_state)
```

---

### Q91: How do you implement RLHF (Reinforcement Learning from Human Feedback)?
**Key Points:**
- Fine-tune models using human preferences
- Train reward model, then use PPO to optimize policy
- Key technique behind ChatGPT

```python
from trl import PPOTrainer, PPOConfig, AutoModelForCausalLMWithValueHead

# Step 1: Train reward model on human preferences
reward_model = train_reward_model(preference_dataset)

# Step 2: PPO training
config = PPOConfig(
    model_name="gpt2",
    learning_rate=1.41e-5,
    batch_size=64
)

model = AutoModelForCausalLMWithValueHead.from_pretrained("gpt2")
ppo_trainer = PPOTrainer(config, model, tokenizer=tokenizer)

# Step 3: Optimize with RL
for batch in dataloader:
    query_tensors = batch["input_ids"]
    response_tensors = ppo_trainer.generate(query_tensors)
    rewards = [reward_model(q, r) for q, r in zip(query_tensors, response_tensors)]
    ppo_trainer.step(query_tensors, response_tensors, rewards)
```

---

### Q92: What are Constitutional AI principles?
**Key Points:**
- Train models to be helpful, harmless, and honest through principles
- Self-critique and revision based on constitutional rules
- Reduces need for human feedback at scale

```python
# Simplified constitutional AI approach
def constitutional_refinement(model, response, principles):
    """
    Principles example:
    - "Responses should be helpful and informative"
    - "Avoid harmful or discriminatory content"
    - "Be honest about limitations"
    """

    for principle in principles:
        # Ask model to critique itself
        critique = model.generate(
            f"Does this response follow the principle '{principle}'? Response: {response}"
        )

        # If violation, revise
        if "no" in critique.lower():
            response = model.generate(
                f"Revise to follow: {principle}. Original: {response}"
            )

    return response
```

---

### Q93: What's the difference between token-level and span-level tasks?
**Key Points:**
- Token-level: Classify each token (NER, POS tagging)
- Span-level: Classify sequences of tokens (QA, chunking)
- Different model architectures and loss functions

```python
# Token-level (NER)
from transformers import AutoModelForTokenClassification

model = AutoModelForTokenClassification.from_pretrained("bert-base-uncased", num_labels=9)
# Each token gets a label: B-PER, I-PER, O, etc.

# Span-level (QA)
from transformers import AutoModelForQuestionAnswering

model = AutoModelForQuestionAnswering.from_pretrained("bert-base-uncased")
# Predicts start and end positions of answer span
```

---

### Q94: What are different text generation strategies?
**Key Points:**
- Greedy: Always pick highest probability token (deterministic)
- Beam search: Keep top-k sequences (more diverse)
- Sampling: Temperature, top-k, top-p control randomness

```python
from transformers import AutoModelForCausalLM, AutoTokenizer

model = AutoModelForCausalLM.from_pretrained("gpt2")
tokenizer = AutoTokenizer.from_pretrained("gpt2")

prompt = tokenizer("Once upon a time", return_tensors="pt")

# Greedy decoding
output = model.generate(**prompt, max_length=50)

# Beam search
output = model.generate(**prompt, num_beams=5, max_length=50)

# Sampling with temperature
output = model.generate(**prompt, do_sample=True, temperature=0.7, max_length=50)

# Top-k sampling
output = model.generate(**prompt, do_sample=True, top_k=50, max_length=50)

# Nucleus (top-p) sampling
output = model.generate(**prompt, do_sample=True, top_p=0.9, max_length=50)
```

---

### Q95: How do you train a custom tokenizer?
**Key Points:**
- Train on your domain-specific corpus
- Choose tokenizer type (BPE, WordPiece, Unigram)
- Improves efficiency for specialized vocabularies

```python
from tokenizers import Tokenizer
from tokenizers.models import BPE
from tokenizers.trainers import BpeTrainer
from tokenizers.pre_tokenizers import Whitespace

# Initialize tokenizer
tokenizer = Tokenizer(BPE(unk_token="[UNK]"))
tokenizer.pre_tokenizer = Whitespace()

# Train on corpus
trainer = BpeTrainer(special_tokens=["[UNK]", "[CLS]", "[SEP]", "[PAD]", "[MASK]"])
tokenizer.train(files=["corpus.txt"], trainer=trainer)

# Save
tokenizer.save("my-tokenizer.json")

# Use with transformers
from transformers import PreTrainedTokenizerFast
fast_tokenizer = PreTrainedTokenizerFast(tokenizer_file="my-tokenizer.json")
```

---

### Q96: How do you merge multiple models?
**Key Points:**
- Combine weights from multiple fine-tuned models
- Methods: averaging, SLERP, task arithmetic
- Can improve generalization or combine capabilities

```python
import torch

def merge_models(model_paths, weights=None):
    if weights is None:
        weights = [1.0 / len(model_paths)] * len(model_paths)

    # Load models
    models = [AutoModel.from_pretrained(path) for path in model_paths]

    # Average weights
    merged_state = {}
    for key in models[0].state_dict().keys():
        merged_state[key] = sum(
            w * m.state_dict()[key] for w, m in zip(weights, models)
        )

    # Create merged model
    merged_model = AutoModel.from_pretrained(model_paths[0])
    merged_model.load_state_dict(merged_state)
    return merged_model

# Usage
merged = merge_models(["model1", "model2"], weights=[0.6, 0.4])
```

---

### Q97: How do you ensemble transformers?
**Key Points:**
- Combine predictions from multiple models
- Reduces variance and improves robustness
- Methods: voting, averaging probabilities, stacking

```python
from transformers import pipeline

# Load multiple models
models = [
    pipeline("sentiment-analysis", model="model1"),
    pipeline("sentiment-analysis", model="model2"),
    pipeline("sentiment-analysis", model="model3")
]

def ensemble_predict(text):
    predictions = [model(text)[0] for model in models]

    # Average probabilities
    avg_score = sum(p['score'] for p in predictions) / len(predictions)
    majority_label = max(set(p['label'] for p in predictions),
                        key=lambda x: sum(p['label'] == x for p in predictions))

    return {"label": majority_label, "score": avg_score}

result = ensemble_predict("This movie is great!")
```

---

### Q98: How do you implement online learning?
**Key Points:**
- Update model continuously as new data arrives
- Balances learning new patterns with retaining old knowledge
- Important for production systems with evolving data

```python
class OnlineLearner:
    def __init__(self, model, learning_rate=1e-5):
        self.model = model
        self.optimizer = torch.optim.AdamW(model.parameters(), lr=learning_rate)
        self.model.train()

    def update(self, new_example):
        # Forward pass
        outputs = self.model(**new_example)
        loss = outputs.loss

        # Backward pass
        loss.backward()
        self.optimizer.step()
        self.optimizer.zero_grad()

        return loss.item()

    def batch_update(self, new_examples, replay_buffer=None):
        # Mix new data with old (to prevent forgetting)
        if replay_buffer:
            new_examples = new_examples + replay_buffer.sample(len(new_examples))

        for example in new_examples:
            self.update(example)
```

---

### Q99: How do you optimize for edge deployment?
**Key Points:**
- Quantize to 8-bit or 4-bit, prune weights
- Convert to mobile-friendly formats (ONNX, TFLite, Core ML)
- Optimize for CPU inference

```python
# Quantization for mobile
from optimum.onnxruntime import ORTModelForSequenceClassification, ORTQuantizer
from optimum.onnxruntime.configuration import AutoQuantizationConfig

model = ORTModelForSequenceClassification.from_pretrained("bert-base-uncased", export=True)

# Dynamic quantization
quantizer = ORTQuantizer.from_pretrained(model)
qconfig = AutoQuantizationConfig.avx512_vnni(is_static=False)
quantizer.quantize(save_dir="./quantized", quantization_config=qconfig)

# Now ~4x smaller and faster on CPU
```

---

### Q100: What are the future trends in transformers?
**Key Points:**
- Multimodal models (any-to-any: text, image, audio, video)
- More efficient architectures (sparse attention, state space models)
- Better alignment with human values and preferences

```python
# Future trends examples:

# 1. Multimodal unified models
from transformers import AutoModel
model = AutoModel.from_pretrained("unified-multimodal-model")
# Single model handles text, images, audio, video

# 2. Efficient architectures (Mamba, RWKV)
from mamba_ssm import Mamba
model = Mamba(d_model=768)  # Linear complexity vs quadratic

# 3. Constitutional AI and alignment
model = load_aligned_model("constitutional-gpt")
# Built-in safety and value alignment

# 4. Continuous learning systems
model = AdaptiveModel("base-model")
model.learn_from_feedback(user_interactions)
```

---

## End of Document

**Total Questions: 100**

Each question includes:
- 3 concise key points
- Code example (max 25 lines)
- Practical focus

Perfect for quick reference and interview preparation! 🚀
