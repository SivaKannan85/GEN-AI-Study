# Prompt Fine-Tuning Q&A

## Basics (1-20)

### 1. What is prompt fine-tuning?
- Process of training a model on task-specific instruction-response pairs
- Adapts pre-trained models to follow specific formats and behaviors
- Uses supervised learning with prompt-completion examples
- More data-efficient than pre-training from scratch
- Enables customization for domain-specific tasks
- Maintains general knowledge while adding specialized capabilities

```python
# Prompt fine-tuning data structure
data = [{"prompt": "Translate:", "completion": "..."}]
```

### 2. How does prompt fine-tuning differ from regular fine-tuning?
- Prompt fine-tuning uses structured instruction-response pairs
- Regular fine-tuning uses raw, unstructured text sequences
- Prompt format teaches the model to follow instructions
- Regular fine-tuning focuses on language modeling objectives
- Prompt fine-tuning results in more controllable outputs
- Better for task-specific applications vs general language understanding

```python
# Regular fine-tuning
data = ["The cat sat on the mat..."]

# Prompt fine-tuning
data = [{"prompt": "Translate:", "completion": "..."}]
```

### 3. What is a training prompt?
- The input portion of a training example
- Shows the model what format to expect at inference
- Should be consistent across all training examples
- Contains the instruction or question for the model
- May include context, examples, or constraints
- Must be carefully designed for task alignment

```python
prompt = "Summarize this text: {text}"
```

### 4. What is a completion in fine-tuning?
- The desired output/response the model should generate
- Target for the model to learn during training
- Should demonstrate the exact format and style desired
- Includes the answer, result, or action to take
- Quality directly impacts model performance
- Must be accurate, consistent, and representative

```python
completion = "The article discusses climate change impacts on ecosystems."
```

### 5. What's the minimum dataset size for prompt fine-tuning?
- Typically 50-100 high-quality examples minimum
- Quality matters significantly more than quantity
- Simple tasks may need fewer examples (20-50)
- Complex tasks may require hundreds or thousands
- Diverse examples are more valuable than duplicates
- Consider validation set size (typically 10-20% of total)

### 6. What format should training data use?
- JSONL (JSON Lines) is the industry standard
- Each line contains one complete training example
- Easy to stream and process incrementally
- Human-readable and version-control friendly
- Supports nested structures for complex data
- Compatible with most training frameworks

```jsonl
{"prompt": "Q: What is AI?", "completion": "A: Artificial Intelligence..."}
{"prompt": "Q: Define ML", "completion": "A: Machine Learning..."}
```

### 7. What is a stop sequence?
- Special token or string signaling generation end
- Prevents the model from continuing indefinitely
- Can be custom-defined per use case
- Often uses newlines, special markers, or delimiters
- Important for controlling output boundaries
- Should be consistent with training data format

```python
stop_sequence = "\n\n###\n\n"
```

### 8. How do you structure a prompt-completion pair?
- Use clear, consistent delimiters between sections
- Include explicit task instructions in the prompt
- Ensure completions start with a space if needed
- End completions with appropriate terminators
- Maintain uniform formatting across all pairs
- Consider token efficiency in your structure

```python
{
    "prompt": "Input: {text}\nTask:",
    "completion": " {output}\n"
}
```

### 9. What is prompt engineering vs fine-tuning?
- Prompt engineering optimizes prompts for existing models
- Fine-tuning modifies the model's internal weights
- Engineering is faster and requires no training
- Fine-tuning provides more consistent, reliable results
- Engineering is limited by base model capabilities
- Fine-tuning can teach completely new behaviors

### 10. When should you fine-tune instead of prompt engineer?
- When you need highly consistent, predictable outputs
- For domain-specific knowledge not in base model
- When you have sufficient quality training data
- To reduce inference costs via smaller prompts
- For proprietary or sensitive tasks requiring privacy
- When prompt engineering approaches hit limitations

### 11. What is few-shot learning in prompts?
- Providing 2-10 examples within the prompt itself
- Teaches the model the task through demonstration
- No weight updates, works with any model
- Examples consume valuable context window space
- Performance varies based on example quality
- Good for quick testing before fine-tuning

```python
prompt = """Translate to French:
English: Hello
French: Bonjour
English: Goodbye
French:"""
```

### 12. What is zero-shot prompting?
- Asking the model to perform tasks without examples
- Relies entirely on base model capabilities
- Most efficient use of context window
- Works well for common, well-understood tasks
- May be inconsistent for complex or novel tasks
- Good baseline before trying few-shot or fine-tuning

```python
prompt = "Translate 'Hello' to French:"
```

### 13. What is the purpose of a system message?
- Sets the overall behavior and personality of the model
- Defines the role the model should assume
- Establishes tone, style, and response guidelines
- Provides high-level constraints and rules
- More persistent than per-request instructions
- Critical for chat-based applications

```python
system = "You are a helpful medical assistant. Provide accurate, evidence-based responses."
```

### 14. What's a prompt template?
- Reusable structure with variable placeholders
- Ensures consistency across similar tasks
- Allows programmatic prompt generation
- Reduces errors from manual prompt writing
- Easy to maintain and update centrally
- Supports parameterization for different inputs

```python
template = "Classify sentiment: {text}\nSentiment:"
```

### 15. What is temperature in generation?
- Controls randomness in token selection
- 0 = deterministic (always picks highest probability)
- 0.7-0.9 = balanced creativity and coherence
- 1.0+ = more random, creative outputs
- Lower for factual tasks, higher for creative ones
- Affects diversity of generated text

```python
temperature = 0.7
```

### 16. What is token limit consideration?
- Maximum combined length of input and output tokens
- Different models have different context windows
- Must budget tokens between prompt and completion
- Longer prompts leave less room for responses
- Exceeding limits causes truncation or errors
- Consider token efficiency in prompt design

```python
max_tokens = 4096
prompt_tokens = 100
max_completion = max_tokens - prompt_tokens
```

### 17. What is prompt prefix?
- Text automatically added before every prompt
- Ensures consistency across all requests
- Can include instructions or formatting
- Reduces repetition in individual prompts
- Often used for role-setting or constraints
- Should be concise to save tokens

```python
prefix = "Answer concisely:\n"
```

### 18. What is prompt suffix?
- Text added after the main prompt content
- Can include final instructions or formatting
- Useful for enforcing output structure
- Helps guide the model's response format
- Should not contradict main prompt content
- Keep minimal to preserve token budget

```python
suffix = "\nProvide only the answer:"
```

### 19. What is a delimiter in prompts?
- Special markers separating different sections
- Helps model distinguish input from instructions
- Reduces ambiguity in complex prompts
- Common choices: ###, ---, <<<>>>, etc.
- Should be unlikely to appear in normal text
- Maintain consistency across training data

```python
delimiter = "###"
prompt = f"Input:{delimiter}{text}{delimiter}Output:"
```

### 20. What is instruction tuning?
- Fine-tuning on diverse instruction-following tasks
- Teaches models to understand and follow commands
- Uses data from many different task types
- Improves generalization to new instructions
- Foundation for chat and assistant models
- Enables zero-shot performance on novel tasks

## Data Preparation (21-40)

### 21. How do you clean training data?
- Remove duplicate prompt-completion pairs
- Fix formatting inconsistencies and encoding errors
- Validate that all required fields are present
- Check for and remove empty or null values
- Normalize whitespace and special characters
- Verify prompt-completion alignment and quality

```python
data = [d for d in data if d['prompt'] and d['completion']]
```

### 22. What is data balancing?
- Ensuring even distribution across categories/tasks
- Prevents model bias toward overrepresented classes
- Important for multi-task or classification scenarios
- Can use oversampling, undersampling, or weighting
- Monitor class distribution in training data
- Particularly critical for imbalanced datasets

```python
from collections import Counter
label_counts = Counter([d['label'] for d in data])
```

### 23. How do you split data for fine-tuning?
- Separate into training and validation sets
- Typical split: 80/20 or 90/10 train/val
- Ensure validation set represents all data types
- Use stratified splitting for classification tasks
- Keep test set separate if evaluating final model
- Never let validation data leak into training

```python
from sklearn.model_selection import train_test_split
train, val = train_test_split(data, test_size=0.2)
```

### 24. What is data augmentation for prompts?
- Creating variations of existing examples
- Paraphrasing prompts while keeping same completion
- Helps model generalize to different phrasings
- Increases effective dataset size
- Should maintain semantic equivalence
- Can use synonyms, reordering, or templates

```python
prompt_variations = [
    "Summarize: {text}",
    "Provide a summary of: {text}",
    "TL;DR: {text}"
]
```

### 25. How do you handle long documents?
- Chunk into smaller, overlapping segments
- Use sliding window approach for continuity
- Summarize before processing if appropriate
- Consider hierarchical processing strategies
- Respect model's maximum token limits
- Maintain context across chunks when possible

```python
def chunk_text(text, size=512):
    return [text[i:i+size] for i in range(0, len(text), size)]
```

### 26. What is prompt consistency?
- Using uniform formatting across all examples
- Same delimiters, prefixes, and structure
- Consistent capitalization and punctuation
- Helps model learn the expected format
- Reduces confusion during training
- Critical for reliable inference behavior

```python
for item in data:
    item['prompt'] = f"Q: {item['question']}\nA:"
```

### 27. How do you validate data quality?
- Check for completeness of all fields
- Verify accuracy of completions
- Ensure appropriate length of responses
- Look for consistency in formatting
- Test for factual correctness where applicable
- Review random samples manually

```python
def validate(item):
    return len(item['prompt']) > 0 and len(item['completion']) > 10
```

### 28. What is label smoothing in text?
- Avoiding overly confident or absolute language
- Using hedging words for uncertainty
- Helps prevent overconfident predictions
- Particularly important for subjective tasks
- Improves calibration of model outputs
- Makes responses more nuanced and realistic

```python
# Instead of: "This is definitely correct"
# Use: "This is likely correct based on the evidence"
```

### 29. How do you handle multi-turn conversations?
- Concatenate turns with clear separators
- Include conversation history in context
- Use role labels (User:, Assistant:, etc.)
- Maintain consistent formatting throughout
- Consider token limits for long conversations
- Truncate older context if necessary

```python
conversation = "User: Hi\nAssistant: Hello!\nUser: How are you?\nAssistant:"
```

### 30. What is prompt normalization?
- Standardizing format and structure
- Converting to consistent case (if appropriate)
- Removing extra whitespace
- Fixing common formatting issues
- Ensuring uniform encoding
- Applying consistently across all data

```python
def normalize(prompt):
    return prompt.strip().lower()
```

### 31. How do you create synthetic training data?
- Use existing models to generate examples
- Apply templates with varied parameters
- Create variations of existing high-quality examples
- Use back-translation for paraphrasing
- Validate synthetic data quality carefully
- Mix with real data for best results

```python
synthetic_prompt = "Generate a customer service question about returns"
```

### 32. What is data deduplication?
- Removing exact or near-duplicate examples
- Prevents model from memorizing repeated patterns
- Improves training efficiency
- Can use hashing or similarity measures
- Important for web-scraped data
- Balance thoroughness with data loss

```python
unique_data = list({d['prompt']: d for d in data}.values())
```

### 33. How do you handle imbalanced datasets?
- Oversample minority classes to increase frequency
- Undersample majority classes to reduce dominance
- Use class weights during training
- Apply synthetic data generation for rare classes
- Monitor per-class performance metrics
- Consider task-specific balancing strategies

```python
from imblearn.over_sampling import RandomOverSampler
```

### 34. What is prompt truncation?
- Cutting prompts that exceed token limits
- Necessary when inputs are too long
- Can truncate from start, end, or middle
- Should preserve most important information
- May require summarization instead
- Test to ensure truncation doesn't hurt quality

```python
def truncate(text, max_len=512):
    return text[:max_len]
```

### 35. How do you encode special characters?
- Use proper JSON escaping for quotes, backslashes
- Handle Unicode characters correctly
- Escape newlines and tabs appropriately
- Consider URL encoding for web content
- Test with edge cases and special symbols
- Ensure consistent encoding across pipeline

```python
import json
safe_text = json.dumps(text)
```

### 36. What is data versioning?
- Tracking changes to training datasets over time
- Essential for reproducibility
- Helps identify what data produced which model
- Enables rollback if quality degrades
- Documents data evolution and improvements
- Critical for debugging and auditing

```python
# data_v1.jsonl, data_v2.jsonl
version = "v2.0"
```

### 37. How do you handle multilingual data?
- Keep language pairs separate for clarity
- Use language tags to identify each language
- Ensure balanced representation across languages
- Consider language-specific tokenization
- Test model performance per language
- Handle code-switching if relevant

```python
prompt = "[EN] Translate to French: Hello"
```

### 38. What is prompt diversity?
- Including varied phrasings for same intent
- Covering different scenarios and edge cases
- Using different vocabulary and complexity levels
- Representing various user populations
- Avoiding template-like repetition
- Improving model robustness

```python
variations = [
    "What is {topic}?",
    "Explain {topic}",
    "Define {topic}"
]
```

### 39. How do you measure dataset quality?
- Calculate average lengths and distributions
- Check for coherence between prompts and completions
- Measure vocabulary diversity
- Assess relevance to target task
- Review manual samples for accuracy
- Test model performance on validation set

```python
avg_prompt_len = sum(len(d['prompt']) for d in data) / len(data)
```

### 40. What is stratified sampling?
- Maintaining class distribution when splitting data
- Ensures validation set is representative
- Particularly important for imbalanced data
- Prevents bias in evaluation metrics
- Used in train/val/test splits
- Critical for fair model assessment

```python
train, val = train_test_split(data, stratify=labels, test_size=0.2)
```

## Training Process (41-60)

### 41. What is learning rate in fine-tuning?
- Controls the step size for weight updates
- Too high: unstable training, divergence
- Too low: slow convergence, local minima
- Typical range: 1e-5 to 5e-5 for fine-tuning
- Often lower than pre-training rates
- Can be adjusted via scheduling during training

```python
learning_rate = 3e-5
```

### 42. What is batch size?
- Number of examples processed together
- Larger batches: more stable gradients, faster throughput
- Smaller batches: more updates, better generalization
- Limited by available GPU memory
- Effective batch size = batch_size × accumulation_steps
- Typical values: 4, 8, 16, 32

```python
batch_size = 8
```

### 43. What is an epoch?
- One complete pass through entire training dataset
- Models often train for 1-5 epochs in fine-tuning
- More epochs risk overfitting
- Monitor validation metrics across epochs
- Early stopping can prevent unnecessary epochs
- Fewer epochs needed with high-quality data

```python
epochs = 3
```

### 44. What is gradient accumulation?
- Accumulating gradients over multiple forward passes
- Simulates larger batch sizes with limited memory
- Updates happen after N accumulation steps
- Allows training with larger effective batches
- Trade-off: slower training speed
- Essential for large models on limited hardware

```python
gradient_accumulation_steps = 4
effective_batch = batch_size * gradient_accumulation_steps
```

### 45. What is early stopping?
- Halting training when validation performance plateaus
- Prevents overfitting on training data
- Saves computation time and resources
- Typically monitors validation loss or accuracy
- Patience parameter controls how long to wait
- Restores best checkpoint, not final one

```python
patience = 3  # Stop if no improvement for 3 epochs
```

### 46. What is a checkpoint?
- Saved snapshot of model state during training
- Includes weights, optimizer state, and metadata
- Allows resuming training after interruption
- Can select best checkpoint based on validation
- Essential for long training runs
- Should include enough info to reproduce training

```python
save_every = 500  # Save every 500 steps
```

### 47. What is weight decay?
- L2 regularization to prevent overfitting
- Penalizes large weight values
- Typical values: 0.01 to 0.1
- Helps with generalization
- Part of most modern optimizers (AdamW)
- Balance between regularization and learning

```python
weight_decay = 0.01
```

### 48. What is warmup?
- Gradually increasing learning rate at start
- Prevents instability in early training
- Typical warmup: 3-10% of total steps
- Linear or cosine warmup schedules
- Particularly important for large learning rates
- Helps model converge more reliably

```python
warmup_steps = 100
```

### 49. What is validation loss?
- Loss computed on held-out validation data
- Indicates how well model generalizes
- Should decrease but not as fast as train loss
- If much higher than train loss: overfitting
- Used for early stopping and checkpoint selection
- More reliable than training loss

```python
if val_loss < best_val_loss:
    best_val_loss = val_loss
```

### 50. What is training loss?
- Loss computed on training data
- Direct signal for weight updates
- Should generally decrease over time
- Can be noisy, especially with small batches
- Lower training loss doesn't always mean better model
- Monitor alongside validation loss

```python
train_losses.append(loss.item())
```

### 51. What is learning rate scheduling?
- Adjusting learning rate during training
- Common schedules: linear decay, cosine, step decay
- Helps avoid local minima and instability
- Typically decreases over time
- Can improve final model quality
- Coordinates with warmup for best results

```python
# Linear decay
lr = initial_lr * (1 - step / total_steps)
```

### 52. What is overfitting?
- Model memorizes training data too well
- Poor performance on new, unseen data
- Training loss much lower than validation loss
- Caused by too many epochs or insufficient data
- Solutions: regularization, more data, early stopping
- Monitor validation metrics to detect

```python
if train_loss << val_loss:
    print("Overfitting detected")
```

### 53. What is underfitting?
- Model hasn't learned enough from data
- Both training and validation loss remain high
- Model is too simple or trained insufficiently
- Solutions: more epochs, larger model, better data
- Less common than overfitting in fine-tuning
- Check if model capacity is adequate

```python
if train_loss > threshold and val_loss > threshold:
    print("Underfitting")
```

### 54. What is gradient clipping?
- Limiting gradient magnitude to prevent explosions
- Prevents training instability
- Typical max norm: 1.0
- Essential for RNNs and large models
- Helps with convergence
- Doesn't prevent learning, just stabilizes it

```python
max_grad_norm = 1.0
```

### 55. What is mixed precision training?
- Using both float16 and float32 during training
- Float16 for forward/backward pass (memory/speed)
- Float32 for weight updates (precision)
- Reduces memory usage by ~50%
- Faster training on modern GPUs
- Requires loss scaling to prevent underflow

```python
use_fp16 = True
```

### 56. What is LoRA (Low-Rank Adaptation)?
- Efficient fine-tuning by updating small matrices
- Freezes base model, trains small adapters
- Reduces trainable parameters by 10-100x
- Much lower memory requirements
- Maintains similar quality to full fine-tuning
- Enables multiple task-specific adapters

```python
lora_rank = 8
lora_alpha = 16
```

### 57. What is adapter tuning?
- Adding small trainable modules to frozen model
- Adapters inserted between transformer layers
- Base model weights remain unchanged
- Enables parameter-efficient fine-tuning
- Can swap adapters for different tasks
- Lower memory and storage requirements

```python
freeze_base_model = True
train_adapter_only = True
```

### 58. What is curriculum learning?
- Training on easy examples first, then harder
- Mimics human learning progression
- Can improve convergence and final quality
- Requires defining "difficulty" metric
- Not always beneficial, task-dependent
- May sort by length, complexity, or other factors

```python
data = sorted(data, key=lambda x: len(x['prompt']))
```

### 59. What is dropout?
- Randomly disabling neurons during training
- Prevents co-adaptation of features
- Acts as regularization to reduce overfitting
- Typical rates: 0.1 to 0.3
- Not used during inference
- Built into most transformer architectures

```python
dropout_rate = 0.1
```

### 60. What is model freezing?
- Keeping certain layers unchanged during training
- Often freeze early layers, train later ones
- Reduces memory and computation requirements
- Preserves general knowledge in base layers
- Allows focusing updates on task-specific layers
- Common in transfer learning scenarios

```python
freeze_layers = [0, 1, 2]  # Freeze first 3 layers
```

## Evaluation (61-80)

### 61. What is perplexity?
- Measure of model's uncertainty/surprise
- Lower perplexity = better language modeling
- Exponential of cross-entropy loss
- Language model evaluation metric
- Not always correlated with task performance
- Useful for comparing language modeling ability

```python
import math
perplexity = math.exp(loss)
```

### 62. What is BLEU score?
- Metric for translation and generation quality
- Compares n-gram overlap with reference
- Ranges from 0 to 100 (or 0 to 1)
- Higher is better
- Can be overly harsh on valid variations
- Industry standard for machine translation

```python
from nltk.translate.bleu_score import sentence_bleu
score = sentence_bleu([reference], hypothesis)
```

### 63. What is ROUGE score?
- Metric for summarization quality
- Multiple variants: ROUGE-1, ROUGE-2, ROUGE-L
- Measures recall of n-grams
- Higher scores indicate better summaries
- Focuses on content coverage
- Widely used in summarization tasks

```python
from rouge import Rouge
rouge = Rouge()
scores = rouge.get_scores(hypothesis, reference)
```

### 64. What is accuracy for classification?
- Percentage of correct predictions
- Simple and intuitive metric
- Can be misleading with imbalanced data
- Should be combined with other metrics
- Easy to interpret and communicate
- Not suitable for regression tasks

```python
accuracy = correct / total
```

### 65. What is F1 score?
- Harmonic mean of precision and recall
- Balances false positives and false negatives
- Better than accuracy for imbalanced data
- Ranges from 0 to 1, higher is better
- Commonly used for classification tasks
- Can compute micro, macro, or weighted F1

```python
f1 = 2 * (precision * recall) / (precision + recall)
```

### 66. What is human evaluation?
- Manual assessment by human raters
- Gold standard for quality measurement
- Expensive and time-consuming
- Subject to annotator bias
- Essential for nuanced tasks
- Should use multiple raters and clear guidelines

```python
ratings = [5, 4, 5, 3, 4]  # Human scores
avg_rating = sum(ratings) / len(ratings)
```

### 67. What is A/B testing?
- Comparing two model versions in production
- Random assignment of users to each version
- Measures real-world performance differences
- Requires statistical significance testing
- More reliable than offline evaluation
- Can test multiple dimensions simultaneously

```python
model_a_wins = 45
model_b_wins = 55
```

### 68. What is consistency check?
- Testing if model gives same answer to similar prompts
- Measures reliability and stability
- Important for production systems
- Can use paraphrased versions of same query
- High consistency desired for deterministic tasks
- Some variation acceptable for creative tasks

```python
outputs = [model(prompt) for _ in range(5)]
consistency = len(set(outputs)) == 1
```

### 69. What is output diversity?
- Measuring variation in generated text
- High diversity can indicate creativity
- Too high may indicate randomness/instability
- Depends on task requirements
- Can measure via unique n-grams or embeddings
- Balance diversity with relevance

```python
unique_outputs = len(set(outputs))
diversity = unique_outputs / total_outputs
```

### 70. What is toxicity detection?
- Checking for harmful, offensive content
- Uses specialized toxicity classifiers
- Important for user-facing applications
- Should be part of safety evaluation
- Filter or flag toxic outputs
- Consider false positives in assessment

```python
toxicity_score = toxicity_model(output)
safe = toxicity_score < 0.5
```

### 71. What is factual accuracy?
- Verifying correctness of generated facts
- Requires external knowledge base or verification
- Critical for information-seeking tasks
- Can use automated fact-checking tools
- Manual verification often necessary
- Track accuracy rate over test set

```python
facts_correct = 8
facts_total = 10
accuracy = facts_correct / facts_total
```

### 72. What is coherence scoring?
- Measuring logical flow and consistency
- Can be automated or manual
- Assesses whether text makes sense
- Important for long-form generation
- Often uses pretrained coherence models
- Complements other quality metrics

```python
coherence_score = 4.2  # Scale 1-5
```

### 73. What is relevance scoring?
- How well output addresses the input prompt
- Can use embedding similarity measures
- Important for question-answering tasks
- Prevents off-topic responses
- Often combined with other metrics
- Can be automated with semantic models

```python
relevance = cosine_similarity(prompt_embedding, output_embedding)
```

### 74. What is hallucination detection?
- Identifying made-up or incorrect information
- Major challenge in LLM deployment
- Requires fact verification against sources
- Can use retrieval-augmented approaches
- Manual review often necessary
- Track hallucination rate for monitoring

```python
verified_claims = 7
total_claims = 10
hallucination_rate = 1 - (verified_claims / total_claims)
```

### 75. What is semantic similarity?
- Measuring meaning similarity beyond exact matches
- Uses embedding models (BERT, Sentence-BERT)
- Ranges from -1 to 1 (cosine similarity)
- Captures paraphrases as similar
- More nuanced than exact string matching
- Useful for retrieval and comparison tasks

```python
from sentence_transformers import util
similarity = util.cos_sim(embedding1, embedding2)
```

### 76. What is response time measurement?
- Tracking how long inference takes
- Critical for production systems
- Measured in milliseconds or seconds
- Includes tokenization, generation, post-processing
- Should test on realistic inputs
- Monitor p50, p95, p99 latencies

```python
import time
start = time.time()
output = model(prompt)
latency = time.time() - start
```

### 77. What is throughput measurement?
- Requests processed per unit time
- Important for capacity planning
- Measured in requests/second or tokens/second
- Depends on batch size and hardware
- Higher throughput reduces infrastructure costs
- Trade-off with latency in some cases

```python
throughput = total_requests / total_time
```

### 78. What is error analysis?
- Systematically categorizing failure modes
- Identifies patterns in model mistakes
- Guides data collection and improvement
- Should track error types and frequencies
- Helps prioritize fixes and enhancements
- Essential for iterative development

```python
errors = {"wrong_format": 5, "incorrect_answer": 3, "incomplete": 2}
```

### 79. What is confidence scoring?
- Model's certainty in its outputs
- Based on probability distributions
- Can use for filtering low-confidence predictions
- Helps identify when to request human review
- Not always well-calibrated without tuning
- Useful for active learning and quality control

```python
confidence = max(probabilities)
```

### 80. What is cross-validation?
- Testing on multiple train/val splits
- Reduces variance in performance estimates
- More reliable than single split
- Computationally expensive (K training runs)
- Common values: K=5 or K=10
- Particularly useful with limited data

```python
from sklearn.model_selection import KFold
kfold = KFold(n_splits=5)
```

## Advanced Techniques (81-100)

### 81. What is prompt chaining?
- Using output of one prompt as input to another
- Breaks complex tasks into steps
- Each step can be specialized and optimized
- Enables reasoning through intermediate steps
- Can improve accuracy on multi-step problems
- Trade-off: increased latency and cost

```python
summary = model(f"Summarize: {text}")
analysis = model(f"Analyze sentiment: {summary}")
```

### 82. What is prompt ensembling?
- Combining outputs from multiple prompts
- Increases robustness and accuracy
- Can use voting, averaging, or selection
- Requires careful combination strategy
- More expensive but often more reliable
- Useful for high-stakes applications

```python
outputs = [model(prompt) for prompt in prompt_variations]
final = majority_vote(outputs)
```

### 83. What is reinforcement learning from human feedback (RLHF)?
- Using human preferences to train reward models
- Reward model guides policy optimization
- Aligns model with human values and preferences
- Used to create ChatGPT and similar assistants
- Requires collecting comparison data from humans
- More complex than supervised fine-tuning

```python
reward = reward_model(prompt, output)
```

### 84. What is parameter-efficient fine-tuning (PEFT)?
- Updating only a small subset of parameters
- Dramatically reduces memory requirements
- Includes LoRA, adapters, prompt tuning
- Maintains competitive performance
- Enables training on consumer hardware
- Can store multiple task-specific adaptations

```python
trainable_params = 0.1  # Only 10% of params
```

### 85. What is prompt compression?
- Reducing prompt length while preserving meaning
- Important for staying within token limits
- Can use summarization or distillation
- Reduces inference costs
- May sacrifice some detail or nuance
- Test to ensure quality is maintained

```python
compressed = compress_prompt(long_prompt, target_length=50)
```

### 86. What is multi-task fine-tuning?
- Training on multiple tasks simultaneously
- Shares knowledge across related tasks
- Can improve generalization
- Requires careful balancing of tasks
- May help with low-resource tasks
- Risk: negative transfer between dissimilar tasks

```python
tasks = ["summarization", "translation", "classification"]
```

### 87. What is domain adaptation?
- Adapting model to specific domain or industry
- Uses domain-specific training data
- Improves performance on specialized vocabulary
- Common in medical, legal, technical fields
- Can start from general model or domain-specific base
- Balance domain expertise with general capabilities

```python
domain = "medical"
domain_data = filter_by_domain(data, domain)
```

### 88. What is instruction following optimization?
- Improving model's ability to follow instructions
- Uses diverse instruction-response training data
- Critical for assistant and chat models
- Teaches format adherence and constraint satisfaction
- Can include negative examples (what not to do)
- Evaluated on held-out instruction types

```python
instruction = "Answer in exactly 3 sentences."
```

### 89. What is context distillation?
- Transferring few-shot behavior to zero-shot
- Model learns to perform task without examples
- Reduces inference cost and latency
- Generates training data using few-shot prompting
- Fine-tunes on that data for zero-shot capability
- Effective for common task patterns

```python
# Train on examples WITH context
# Deploy WITHOUT needing examples
```

### 90. What is prompt tuning?
- Learning continuous prompt embeddings
- Only prompt tokens are trainable, model frozen
- Extremely parameter-efficient
- Prompts are vectors, not discrete text
- Can be combined with other PEFT methods
- Performance competitive with full fine-tuning

```python
learnable_prompt_tokens = 20
```

### 91. What is prefix tuning?
- Optimizing continuous prefix vectors
- Similar to prompt tuning but affects all layers
- Prefixes prepended to keys and values
- More expressive than prompt tuning alone
- Requires fewer parameters than full fine-tuning
- Good balance of efficiency and performance

```python
prefix_length = 10
```

### 92. What is retrieval-augmented fine-tuning?
- Combining retrieval with fine-tuned generation
- Model learns to use retrieved context effectively
- Reduces hallucination and improves factuality
- Requires retrieval system and indexed knowledge
- More complex than standard fine-tuning
- Particularly useful for knowledge-intensive tasks

```python
context = retrieve_relevant_docs(query)
prompt = f"Context: {context}\nQuery: {query}\nAnswer:"
```

### 93. What is dynamic prompting?
- Adjusting prompts based on user/context
- Personalizes interaction for different users
- Can adapt difficulty, verbosity, formality
- Requires user profiling or context detection
- Improves user experience and engagement
- More complex prompt management

```python
if user_expertise == "beginner":
    prompt = "Explain simply: {topic}"
else:
    prompt = "Provide technical details: {topic}"
```

### 94. What is meta-learning for prompts?
- Learning how to create effective prompts
- Uses prompt optimization techniques
- Can generate prompts for new tasks
- Automates part of prompt engineering
- Requires meta-training on diverse tasks
- Emerging area of research

```python
meta_prompt = "Generate the best prompt for: {task}"
```

### 95. What is prompt injection prevention?
- Protecting against malicious prompt manipulation
- Users try to override instructions or constraints
- Use input validation and sanitization
- Employ instruction hierarchies (system > user)
- Monitor for suspicious patterns
- Critical for production systems

```python
sanitized = remove_injection_attempts(user_input)
```

### 96. What is controllable generation?
- Guiding specific output characteristics
- Control attributes: length, style, tone, format
- Can use control codes or conditional training
- Enables more predictable outputs
- Important for constrained applications
- Balance control with naturalness

```python
prompt = f"Write in {tone} tone with {length} words: {topic}"
```

### 97. What is style transfer fine-tuning?
- Adapting model to specific writing styles
- Learns to emulate author, brand, or format
- Requires style-specific training data
- Useful for content generation at scale
- Must preserve factual accuracy
- Can combine multiple style dimensions

```python
prompt = f"Rewrite in {style} style: {text}"
```

### 98. What is bias mitigation?
- Reducing unwanted biases in model outputs
- Address demographic, cultural, or other biases
- Use balanced training data across groups
- Apply debiasing techniques during training
- Regular evaluation on fairness metrics
- Ongoing challenge requiring vigilance

```python
balanced_data = balance_by_demographics(data)
```

### 99. What is iterative refinement?
- Improving outputs through multiple passes
- Model critiques and improves its own output
- Can be automated or guided by prompts
- Useful for complex reasoning or creative tasks
- Increases cost but may improve quality
- Requires careful design to avoid degradation

```python
output = model(prompt)
refined = model(f"Improve this response: {output}")
```

### 100. What is zero-shot to few-shot adaptation?
- Converting zero-shot tasks to few-shot format
- Retrieves relevant examples for each query
- Improves performance without retraining
- Requires example database and retrieval system
- More flexible than fixed few-shot prompts
- Can adapt to distribution shift

```python
examples = get_few_shot_examples(task, k=3)
prompt = f"{examples}\n{new_query}"
```

---

# LLM Fine-Tuning Q&A (101-200)

## Model Architecture & Selection (101-120)

### 101. What are transformer layers in LLMs?
- Core building blocks of modern language models
- Each layer has self-attention and feed-forward components
- Self-attention learns token relationships
- Feed-forward network processes attended representations
- Residual connections and layer normalization stabilize training
- Stacking multiple layers enables hierarchical learning

```python
num_layers = 12
hidden_size = 768
num_attention_heads = 12
```

### 102. What is model quantization?
- Reducing precision of model weights
- Converts float32 to int8, int4, or other lower precision
- Reduces memory usage by 2-8x
- May slightly decrease accuracy
- Enables deployment on resource-constrained devices
- Can quantize during or after training

```python
# 8-bit quantization
load_in_8bit = True
```

### 103. What is QLoRA?
- Combines quantization with LoRA fine-tuning
- Quantizes base model to 4-bit precision
- Trains LoRA adapters at higher precision
- Dramatically reduces memory requirements
- Enables fine-tuning large models on single GPU
- Maintains quality competitive with full precision

```python
bits = 4
lora_rank = 64
```

### 104. What is the difference between encoder-only and decoder-only models?
- Encoder-only (BERT): bidirectional, good for understanding
- Decoder-only (GPT): unidirectional, good for generation
- Encoder-only sees full context in both directions
- Decoder-only uses causal masking (only sees past)
- Different use cases: classification vs generation
- Encoder-decoder models combine both approaches

```python
# Encoder-only
model_type = "bert-base"
# Decoder-only
model_type = "gpt2"
```

### 105. What is model parallelism?
- Splitting a single model across multiple GPUs
- Different parts of model on different devices
- Necessary for models too large for one GPU
- Adds communication overhead between GPUs
- Can combine with data parallelism
- Enables training of extremely large models

```python
device_map = "auto"  # Automatic device distribution
```

### 106. What is data parallelism?
- Replicating entire model on each GPU
- Each GPU processes different data batch
- Gradients synchronized across GPUs
- Most common parallelism strategy
- Scales well with number of GPUs
- Limited by batch size and memory per GPU

```python
num_gpus = 4
per_gpu_batch = 2
total_batch = num_gpus * per_gpu_batch
```

### 107. What is gradient checkpointing?
- Trading compute for memory savings
- Recomputes activations during backward pass
- Doesn't store all activations in memory
- Reduces memory usage significantly
- Increases training time by ~20-30%
- Essential for training large models

```python
gradient_checkpointing = True
```

### 108. What is flash attention?
- Optimized implementation of attention mechanism
- Reduces memory usage and increases speed
- Uses tiling and recomputation strategies
- Particularly effective for long sequences
- Requires specific GPU architectures
- Can provide 2-4x speedup

```python
use_flash_attention = True
```

### 109. What is the attention mechanism?
- Allows model to focus on relevant parts of input
- Computes relationships between all token pairs
- Uses queries, keys, and values
- Scaled dot-product attention is most common
- Computational complexity is O(n²) in sequence length
- Core innovation enabling transformer success

```python
attention_scores = query @ key.T / sqrt(d_k)
```

### 110. What is causal masking?
- Prevents model from seeing future tokens
- Essential for autoregressive generation
- Creates lower-triangular attention matrix
- Used in decoder-only models (GPT)
- Ensures predictions only use past context
- Critical for language modeling objective

```python
mask = torch.tril(torch.ones(seq_len, seq_len))
```

### 111. What is positional encoding?
- Adds position information to token embeddings
- Transformers have no inherent position awareness
- Can be learned or fixed (sinusoidal)
- Enables model to use word order
- Different approaches: absolute, relative, rotary
- Critical for sequential understanding

```python
position_ids = torch.arange(seq_len)
```

### 112. What is vocabulary size?
- Number of unique tokens model can process
- Larger vocab: fewer tokens per text, more parameters
- Smaller vocab: more tokens per text, less parameters
- Typical range: 30K-100K tokens
- Determined by tokenizer training
- Affects model size and efficiency

```python
vocab_size = 50257  # GPT-2
```

### 113. What is embedding dimension?
- Size of vector representing each token
- Larger dimensions: more expressive, more parameters
- Typical values: 768, 1024, 2048, 4096
- Usually matches hidden size of model
- First layer of transformer
- Trade-off between capacity and efficiency

```python
embedding_dim = 768
```

### 114. What is the context window?
- Maximum sequence length model can process
- Limited by positional encoding and memory
- Longer contexts: better understanding, more cost
- Common sizes: 512, 2048, 4096, 8192 tokens
- Recent models extend to 100K+ tokens
- Critical constraint for many applications

```python
max_seq_length = 2048
```

### 115. What is model initialization?
- Setting initial weights before training
- Usually loads pre-trained checkpoint
- Critical for transfer learning success
- Random initialization for training from scratch
- Affects convergence speed and final quality
- Should match architecture exactly

```python
from transformers import AutoModelForCausalLM
model = AutoModelForCausalLM.from_pretrained("base-model")
```

### 116. What is tokenizer compatibility?
- Ensuring tokenizer matches model's vocabulary
- Mismatched tokenizer causes errors or poor performance
- Tokenizer and model trained together
- Must use same special tokens (BOS, EOS, PAD)
- Version compatibility important
- Always load tokenizer from same checkpoint

```python
from transformers import AutoTokenizer
tokenizer = AutoTokenizer.from_pretrained("same-model-name")
```

### 117. What is special token handling?
- Managing BOS (beginning), EOS (end), PAD (padding) tokens
- Critical for proper sequence formatting
- Different models use different conventions
- PAD token often set to EOS for decoder models
- Affects loss calculation and generation
- Must be configured correctly for training

```python
tokenizer.pad_token = tokenizer.eos_token
```

### 118. What is model dtype?
- Data type for storing model weights
- Float32: full precision, more memory
- Float16: half precision, 2x memory savings
- Bfloat16: better range than float16
- Affects training stability and memory
- Can mix dtypes (mixed precision training)

```python
torch_dtype = torch.float16  # or bfloat16, float32
```

### 119. What is activation function?
- Non-linear transformation in neural networks
- Enables learning of complex patterns
- Common choices: GELU, ReLU, SwiGLU
- GELU most common in transformers
- Affects model expressiveness
- Different functions have different properties

```python
# Common: GELU, ReLU, SwiGLU
activation = "gelu"
```

### 120. What is layer normalization?
- Normalizes activations across features
- Stabilizes training of deep networks
- Applied before or after attention/FFN
- Different from batch normalization
- Essential for transformer training
- Has learnable scale and shift parameters

```python
layer_norm_eps = 1e-5
```

## Memory & Optimization (121-140)

### 121. What is GPU memory management?
- Efficiently allocating and freeing VRAM
- PyTorch caches allocations for speed
- Can manually clear cache to free memory
- Monitor usage to prevent OOM errors
- Fragmentation can cause issues
- Balance between performance and availability

```python
torch.cuda.empty_cache()
```

### 122. What is batch size optimization?
- Finding largest batch fitting in memory
- Larger batches: better throughput, more stable gradients
- Binary search to find maximum
- Must account for gradient accumulation
- Different for training vs inference
- Depends on model size and sequence length

```python
# Start small and increase
batch_size = 1
while memory_ok:
    batch_size *= 2
```

### 123. What is CPU offloading?
- Moving inactive data to RAM from VRAM
- Reduces GPU memory requirements
- Significantly slower than GPU memory
- Used for very large models
- Trade-off: memory vs speed
- Can offload parameters, optimizer states, gradients

```python
cpu_offload = True
```

### 124. What is activation checkpointing?
- Selective recomputation of activations
- Reduces memory by not storing all intermediates
- Recomputes during backward pass
- Different from gradient checkpointing (same concept)
- Critical for large models
- Configuration affects memory/speed trade-off

```python
use_reentrant = False
gradient_checkpointing_kwargs = {"use_reentrant": use_reentrant}
```

### 125. What is optimizer state management?
- Optimizers store momentum and variance
- AdamW stores two states per parameter
- Can double memory requirements
- 8-bit optimizers reduce this overhead
- States can be offloaded to CPU
- Critical consideration for large models

```python
optimizer = "adamw_torch"
adam_beta1 = 0.9
adam_beta2 = 0.999
```

### 126. What is 8-bit optimizers?
- Quantized optimizer states for memory efficiency
- Reduces optimizer memory by ~75%
- Minimal impact on training quality
- Enables training larger models
- Slight computational overhead
- Implemented in libraries like bitsandbytes

```python
optim = "adamw_8bit"
```

### 127. What is memory-efficient attention?
- Optimized attention implementations
- Flash Attention is most popular
- Reduces memory quadratic in sequence length
- Enables longer context windows
- Faster than standard attention
- Requires compatible hardware

```python
attn_implementation = "flash_attention_2"
```

### 128. What is model sharding?
- Distributing model parameters across devices
- FSDP (Fully Sharded Data Parallel) is common
- Each device holds subset of parameters
- All-gather during forward/backward
- Reduces per-device memory requirements
- Enables training larger models

```python
fsdp = "full_shard"
```

### 129. What is DeepSpeed?
- Microsoft's library for large-scale training
- Provides ZeRO optimization stages
- Includes pipeline parallelism
- Offers 3D parallelism (data, model, pipeline)
- Configuration-driven optimization
- Widely used for training large LLMs

```python
deepspeed = "ds_config.json"
```

### 130. What is ZeRO optimization?
- Zero Redundancy Optimizer from DeepSpeed
- Stage 1: Shard optimizer states
- Stage 2: Shard gradients
- Stage 3: Shard parameters
- Dramatically reduces memory per device
- Enables training trillion-parameter models

```python
zero_stage = 3  # ZeRO-3
```

### 131. What is tensor parallelism?
- Splitting individual weight matrices across devices
- Each device computes part of matrix multiplication
- Requires frequent communication
- Good for very wide models
- Often combined with pipeline parallelism
- Implemented in Megatron-LM

```python
tensor_parallel_size = 2
```

### 132. What is pipeline parallelism?
- Splitting layers sequentially across devices
- Different stages on different devices
- Micro-batching to maintain efficiency
- Reduces memory per device
- Communication only between adjacent stages
- Enables training very deep models

```python
pipeline_parallel_size = 4
```

### 133. What is accumulation memory?
- Memory needed for gradient accumulation
- Stores gradients across multiple batches
- Enables larger effective batch sizes
- Must be cleared after optimizer step
- Proportional to number of accumulation steps
- Consider in memory planning

```python
accum_steps = 8
```

### 134. What is memory profiling?
- Tracking detailed memory usage during training
- Identifies memory bottlenecks
- PyTorch Profiler provides detailed analysis
- Can profile by operation type
- Helps optimize memory consumption
- Essential for debugging OOM issues

```python
import torch.profiler
with torch.profiler.profile(profile_memory=True) as prof:
    pass
```

### 135. What is OOM (Out of Memory) handling?
- Strategies when GPU memory exhausted
- Reduce batch size as emergency measure
- Can implement automatic batch size reduction
- Prevent training crashes
- Log when it occurs for analysis
- Better to prevent than handle

```python
try:
    output = model(input)
except torch.cuda.OutOfMemoryError:
    batch_size //= 2
```

### 136. What is memory footprint estimation?
- Calculating required memory before training
- Parameters: 4 bytes per float32 parameter
- Gradients: same as parameters
- Optimizer: 2x parameters for AdamW
- Activations: depends on batch and sequence length
- Plan hardware requirements in advance

```python
params = sum(p.numel() for p in model.parameters())
memory_gb = params * 4 / 1e9  # 4 bytes per float32
```

### 137. What is swap memory?
- Using disk storage when RAM is full
- Extremely slow compared to RAM
- Should be avoided if possible
- Last resort for memory limitations
- Can make training impractically slow
- Better to reduce model or batch size

```python
# Generally avoid - very slow
offload_folder = "/tmp/offload"
```

### 138. What is mixed precision benefits?
- Using float16 for speed and memory
- Approximately 2x memory reduction
- Faster matrix operations on modern GPUs
- Requires loss scaling for stability
- Minimal quality impact with proper setup
- Standard practice for modern training

```python
fp16 = True  # 2x memory reduction
```

### 139. What is bfloat16?
- Brain floating point format
- Same range as float32, less precision than float16
- Better for training stability
- Doesn't require loss scaling
- Supported on newer hardware (A100, H100)
- Increasingly preferred over float16

```python
bf16 = True  # Better for training stability
```

### 140. What is memory monitoring?
- Real-time tracking of GPU memory usage
- Helps identify memory leaks
- Monitor allocated vs reserved memory
- Track peak usage during training
- Use for capacity planning
- Essential for production systems

```python
allocated = torch.cuda.memory_allocated() / 1e9
print(f"GPU memory: {allocated:.2f}GB")
```

## Training Strategies (141-160)

### 141. What is full fine-tuning?
- Updating all parameters in the model
- Requires most memory and compute
- Generally achieves best task performance
- Risk of catastrophic forgetting
- Expensive for large models
- Creates entirely new model checkpoint

```python
for param in model.parameters():
    param.requires_grad = True
```

### 142. What is partial fine-tuning?
- Training only specific layers or modules
- Often train top layers, freeze bottom
- Reduces memory and compute requirements
- Preserves general knowledge in frozen layers
- May underperform full fine-tuning
- Good middle ground for efficiency

```python
for name, param in model.named_parameters():
    param.requires_grad = "layer.11" in name
```

### 143. What is continual learning?
- Learning new tasks without forgetting old ones
- Catastrophic forgetting is main challenge
- Techniques: replay buffers, EWC, PackNet
- Important for lifelong learning systems
- Requires careful balancing of objectives
- Active research area

```python
# Use replay buffer or elastic weight consolidation
ewc_lambda = 0.4
```

### 144. What is catastrophic forgetting?
- Loss of previous knowledge when learning new tasks
- Common problem in neural networks
- Caused by weight overwriting
- Mitigated by replay, regularization, or architecture
- Evaluate on old tasks to detect
- Major challenge for continual learning

```python
# Monitor old task performance
old_task_loss = evaluate(model, old_data)
```

### 145. What is knowledge distillation?
- Training smaller student from larger teacher
- Student learns to mimic teacher's outputs
- Enables model compression
- Uses soft labels (probabilities) from teacher
- Can preserve most of teacher's performance
- Reduces deployment costs

```python
loss = kl_div(student_logits, teacher_logits)
```

### 146. What is self-distillation?
- Model learns from its own predictions
- Can improve calibration and performance
- Uses ensemble of model checkpoints
- Different from standard distillation
- Helps with regularization
- Useful for model refinement

```python
teacher_output = model(input).detach()
```

### 147. What is online learning?
- Updating model continuously with new data
- No distinct training/deployment phases
- Adapts to distribution shifts
- Requires careful stability management
- Can lead to catastrophic forgetting
- Important for dynamic environments

```python
for batch in data_stream:
    update_model(batch)
```

### 148. What is batch learning?
- Training on entire dataset in batches
- Standard approach for most applications
- Clear train/eval separation
- More stable than online learning
- Requires retraining for updates
- Well-understood and reliable

```python
for epoch in range(num_epochs):
    for batch in full_dataset:
        train_step(batch)
```

### 149. What is mini-batch gradient descent?
- Computing gradients on small batches
- Balance between SGD and full-batch
- Most common training approach
- Typical batch sizes: 8, 16, 32, 64
- Provides noisy but useful gradient estimates
- Enables efficient GPU utilization

```python
batch_size = 32
```

### 150. What is stochastic gradient descent?
- Updating weights after each single example
- Highest variance in gradient estimates
- Rarely used in modern deep learning
- Very slow convergence
- Can escape local minima due to noise
- Mostly of historical interest

```python
batch_size = 1
```

### 151. What is momentum?
- Accumulates gradients across steps
- Accelerates convergence in consistent directions
- Dampens oscillations
- Typical value: 0.9
- Used in SGD and other optimizers
- Helps escape local minima

```python
momentum = 0.9
```

### 152. What is Nesterov momentum?
- Look-ahead variant of momentum
- Computes gradient at predicted position
- Often converges faster than standard momentum
- Slightly more complex to implement
- Theoretical convergence benefits
- Available in most optimization libraries

```python
nesterov = True
```

### 153. What is AdamW optimizer?
- Variant of Adam with decoupled weight decay
- Most popular optimizer for transformers
- Adaptive learning rates per parameter
- Combines momentum and RMSProp
- Better generalization than Adam
- Industry standard for LLM training

```python
optimizer = torch.optim.AdamW(params, lr=5e-5, weight_decay=0.01)
```

### 154. What is learning rate finder?
- Automated method to find optimal learning rate
- Gradually increases LR and monitors loss
- Plot shows relationship between LR and loss
- Choose LR where loss decreases fastest
- Popularized by fast.ai
- Good starting point for tuning

```python
# Start low, increase, plot loss
lr_range = (1e-7, 1e-1)
```

### 155. What is cyclic learning rate?
- LR oscillates between bounds during training
- Can help escape local minima
- May improve generalization
- Requires tuning cycle length and bounds
- Less common than other schedules
- Can be combined with warmup

```python
base_lr = 1e-5
max_lr = 1e-3
```

### 156. What is cosine annealing?
- LR follows cosine curve from max to min
- Smooth, gradual decrease
- Popular for transformer training
- Can restart (cosine annealing with restarts)
- Often combined with warmup
- Well-studied and reliable

```python
scheduler = torch.optim.lr_scheduler.CosineAnnealingLR(optimizer, T_max=epochs)
```

### 157. What is reduce on plateau?
- Reduces LR when metric stops improving
- Reactive rather than scheduled
- Requires patience parameter
- Good when optimal schedule unknown
- Can lead to training stagnation
- Monitor validation metric

```python
scheduler = ReduceLROnPlateau(optimizer, patience=2)
```

### 158. What is linear warmup with decay?
- Standard LR schedule for transformers
- Linear increase for warmup period
- Linear or cosine decay after
- Warmup typically 3-10% of steps
- Stabilizes early training
- Well-established best practice

```python
warmup_ratio = 0.06
```

### 159. What is loss scaling?
- Multiplies loss to prevent underflow
- Necessary for float16 training
- Gradients can be very small
- Scales up before backward pass
- Scales down before optimizer step
- Automatic in modern frameworks

```python
scaler = torch.cuda.amp.GradScaler()
```

### 160. What is gradient noise?
- Adding random noise to gradients
- Can act as regularization
- May help escape local minima
- Usually small amount (1-5%)
- Less common than other techniques
- Research suggests modest benefits

```python
noise = torch.randn_like(grad) * 0.01
```

## Data Handling (161-180)

### 161. What is tokenization strategy?
- Method for converting text to tokens
- Subword tokenization most common
- Balances vocabulary size and sequence length
- Different strategies: BPE, WordPiece, Unigram
- Affects model performance and efficiency
- Must be consistent between training and inference

```python
tokenizer.tokenize("Hello world")
# ['Hello', 'Ġworld']
```

### 162. What is BPE (Byte Pair Encoding)?
- Iteratively merges most frequent character pairs
- Creates subword vocabulary
- Used by GPT, RoBERTa models
- Handles unknown words through subwords
- No special handling for word boundaries
- Deterministic encoding

```python
# Merges frequent character pairs
tokenizer_type = "BPE"
```

### 163. What is WordPiece?
- Subword tokenization used by BERT
- Similar to BPE but different algorithm
- Uses ## to indicate subword pieces
- Likelihood-based merging criterion
- Good for morphologically rich languages
- Proprietary to Google originally

```python
# Uses ## for subword pieces
tokens = ["play", "##ing"]
```

### 164. What is SentencePiece?
- Language-agnostic tokenization
- Treats text as raw byte stream
- No pre-tokenization required
- Works well for non-space-separated languages
- Can use BPE or Unigram algorithm
- Increasingly popular for multilingual models

```python
# Treats text as raw bytes
tokenizer_type = "sentencepiece"
```

### 165. What is padding strategy?
- Making sequences uniform length for batching
- Can pad to max length or longest in batch
- Padding tokens ignored in attention
- Affects memory usage significantly
- Dynamic padding more efficient
- Must configure padding token

```python
padding = "max_length"  # or "longest"
```

### 166. What is truncation?
- Cutting sequences exceeding max length
- Can truncate from start, end, or intelligently
- Necessary for long documents
- May lose important information
- Should test impact on task performance
- Consider chunking as alternative

```python
truncation = True
max_length = 512
```

### 167. What is attention mask?
- Binary mask indicating which tokens to attend to
- 1 for real tokens, 0 for padding
- Prevents attention to padding tokens
- Essential for variable-length sequences
- Automatically created by tokenizers
- Used in attention computation

```python
attention_mask = (input_ids != pad_token_id).long()
```

### 168. What is dynamic padding?
- Padding to longest sequence in each batch
- More memory-efficient than fixed padding
- Reduces wasted computation on padding
- Requires custom collate function
- Standard in HuggingFace datasets
- Particularly beneficial for varied lengths

```python
from transformers import DataCollatorWithPadding
collator = DataCollatorWithPadding(tokenizer)
```

### 169. What is sequence packing?
- Combining multiple short examples into one sequence
- Maximizes GPU utilization
- Reduces wasted padding
- Requires careful attention mask handling
- More complex data preprocessing
- Significant efficiency gains for short sequences

```python
# Pack short sequences together
packed = concat([seq1, sep, seq2])
```

### 170. What is data streaming?
- Loading data on-the-fly during training
- Doesn't load entire dataset into memory
- Essential for very large datasets
- Slightly slower than in-memory
- Enables training on unlimited data
- Supported by HuggingFace datasets

```python
dataset = load_dataset("data", streaming=True)
```

### 171. What is data caching?
- Saving preprocessed data for reuse
- Avoids recomputing tokenization
- Significantly speeds up repeated runs
- Uses disk space for cache
- Cache invalidated by preprocessing changes
- Standard in modern training pipelines

```python
dataset = dataset.map(preprocess, cache_file_name="cache.arrow")
```

### 172. What is data shuffling?
- Randomizing order of training examples
- Prevents order-based overfitting
- Important for SGD-based training
- Should use consistent seed for reproducibility
- Reshuffle each epoch typically
- Critical for good generalization

```python
dataset = dataset.shuffle(seed=42)
```

### 173. What is data filtering?
- Removing unwanted or low-quality examples
- Can filter by length, quality, content
- Improves training efficiency
- May introduce biases
- Should document filtering criteria
- Balance quality with data quantity

```python
dataset = dataset.filter(lambda x: len(x['text']) > 100)
```

### 174. What is data mapping?
- Applying transformations to all examples
- Used for tokenization, formatting
- Can be parallelized for speed
- Should be deterministic
- Caching recommended
- Core of data preprocessing pipeline

```python
dataset = dataset.map(lambda x: tokenizer(x['text']))
```

### 175. What is batching strategy?
- How examples are grouped for processing
- Fixed-size batches most common
- Can batch by tokens instead of sequences
- Affects memory usage and speed
- Should shuffle before batching
- Critical for training efficiency

```python
dataloader = DataLoader(dataset, batch_size=8, shuffle=True)
```

### 176. What is collate function?
- Custom logic for combining examples into batches
- Handles padding, truncation, formatting
- Required for variable-length sequences
- Can implement complex batching strategies
- PyTorch DataLoader uses collate_fn parameter
- Flexibility for custom data formats

```python
def collate(batch):
    return {k: torch.stack([b[k] for b in batch]) for k in batch[0]}
```

### 177. What is prefetching?
- Loading next batch while training on current
- Reduces data loading bottleneck
- Uses additional CPU/memory
- Typically 2-4 batches ahead
- Implemented in DataLoader
- Improves GPU utilization

```python
dataloader = DataLoader(dataset, prefetch_factor=2)
```

### 178. What is num workers?
- Parallel processes for data loading
- Reduces data loading time
- Typical values: 2-8 workers
- More workers use more CPU/memory
- Diminishing returns after certain point
- Balance with system resources

```python
num_workers = 4
```

### 179. What is pin memory?
- Pinning memory for faster GPU transfer
- Reduces data transfer latency
- Uses non-pageable RAM
- Small memory overhead
- Recommended when training on GPU
- Simple performance optimization

```python
pin_memory = True
```

### 180. What is persistent workers?
- Keeping worker processes alive between epochs
- Avoids worker startup overhead
- Saves time when workers are expensive to initialize
- Uses more memory
- Beneficial for large datasets
- Simple configuration option

```python
persistent_workers = True
```

## Distributed Training (181-200)

### 181. What is DDP (DistributedDataParallel)?
- PyTorch's standard distributed training method
- Replicates model across GPUs
- Synchronizes gradients via all-reduce
- Each GPU processes different data
- Near-linear scaling with GPUs
- Most widely used parallelism strategy

```python
model = torch.nn.parallel.DistributedDataParallel(model)
```

### 182. What is rank in distributed training?
- Unique identifier for each process
- Rank 0 is typically the main process
- Used for coordinating operations
- Determines which data shard to process
- Important for logging and checkpointing
- Global rank across all nodes

```python
rank = torch.distributed.get_rank()
```

### 183. What is world size?
- Total number of processes in training
- Equals number of GPUs typically
- Used for averaging gradients
- Important for batch size calculations
- Determines parallelism degree
- Fixed for duration of training

```python
world_size = torch.distributed.get_world_size()
```

### 184. What is local rank?
- GPU index on current machine/node
- Different from global rank in multi-node
- Used for device assignment
- Typically from environment variable
- Range: 0 to (GPUs per node - 1)
- Important for CUDA device selection

```python
local_rank = int(os.environ["LOCAL_RANK"])
```

### 185. What is gradient all-reduce?
- Synchronizing gradients across all processes
- Each GPU computes gradients on its data
- All-reduce sums and averages gradients
- Ensures all GPUs have same gradients
- Happens automatically in DDP
- Communication bottleneck for many GPUs

```python
torch.distributed.all_reduce(gradients)
```

### 186. What is broadcast?
- Sending data from one process to all others
- Used for initialization and synchronization
- Rank 0 typically source
- Ensures all processes start with same state
- Efficient one-to-many communication
- Used for distributing model or config

```python
torch.distributed.broadcast(tensor, src=0)
```

### 187. What is gather operation?
- Collecting tensors from all processes
- Opposite of scatter
- Results collected at one process (usually rank 0)
- Used for aggregating metrics
- Can gather to all processes (all_gather)
- Memory intensive at gathering process

```python
gathered = [torch.zeros_like(tensor) for _ in range(world_size)]
torch.distributed.all_gather(gathered, tensor)
```

### 188. What is scatter operation?
- Distributing different data to each process
- One-to-many communication
- Opposite of gather
- Used for data distribution
- Each process receives unique shard
- Efficient data partitioning

```python
torch.distributed.scatter(tensor, scatter_list, src=0)
```

### 189. What is barrier synchronization?
- Blocking until all processes reach point
- Ensures coordinated execution
- Used before critical operations
- Can cause deadlocks if not careful
- Helps debugging distributed issues
- Minimal performance impact if balanced

```python
torch.distributed.barrier()
```

### 190. What is NCCL backend?
- NVIDIA's collective communication library
- Optimized for GPU communication
- Fastest backend for NVIDIA GPUs
- Supports InfiniBand for multi-node
- Required for efficient distributed training
- Default choice for GPU training

```python
torch.distributed.init_process_group(backend="nccl")
```

### 191. What is Gloo backend?
- Facebook's collective communication library
- Works on both CPU and GPU
- Good for CPU-only training
- Slower than NCCL for GPUs
- More portable across hardware
- Fallback when NCCL unavailable

```python
backend = "gloo"
```

### 192. What is process group?
- Subset of processes for communication
- Enables selective synchronization
- Can have multiple groups
- Useful for complex parallelism patterns
- Reduces communication overhead
- Advanced distributed training feature

```python
group = torch.distributed.new_group([0, 1, 2])
```

### 193. What is gradient bucketing?
- Grouping gradients for efficient all-reduce
- Overlaps communication with computation
- Reduces communication overhead
- Configurable bucket size
- Automatic in DDP
- Performance optimization

```python
bucket_cap_mb = 25
```

### 194. What is find_unused_parameters?
- Handling parameters not in forward pass
- Necessary for conditional computation
- Adds overhead to find unused params
- Can cause errors if misconfigured
- Use only when needed
- Debug option for DDP

```python
ddp_model = DDP(model, find_unused_parameters=True)
```

### 195. What is static graph?
- Declaring computation graph is unchanging
- Enables DDP optimizations
- Faster than dynamic graph
- Can't change model structure between iterations
- Most models have static graphs
- Performance optimization

```python
ddp_model._set_static_graph()
```

### 196. What is torch.compile?
- PyTorch 2.0+ JIT compiler
- Optimizes model execution
- Can provide 30-50% speedup
- Works with distributed training
- May have compatibility issues
- Still evolving feature

```python
compiled_model = torch.compile(model)
```

### 197. What is FSDP (Fully Sharded Data Parallel)?
- Advanced sharding for very large models
- Shards parameters, gradients, optimizer states
- Reduces memory per GPU dramatically
- More complex than DDP
- Essential for 70B+ parameter models
- PyTorch's answer to DeepSpeed ZeRO

```python
from torch.distributed.fsdp import FullyShardedDataParallel
model = FullyShardedDataParallel(model)
```

### 198. What is activation offloading?
- Moving activations to CPU during training
- Reduces GPU memory significantly
- Adds CPU-GPU transfer overhead
- Used with FSDP for extreme cases
- Trade memory for speed
- Enables training larger models

```python
fsdp_config = {"cpu_offload": True}
```

### 199. What is async checkpointing?
- Saving checkpoints without blocking training
- Continues training while saving
- Reduces checkpoint overhead
- More complex implementation
- Can save minutes in long training
- Important for large models

```python
torch.save(model.state_dict(), "checkpoint.pt", _use_new_zipfile_serialization=False)
```

### 200. What is elastic training?
- Handling node failures during training
- Automatically recovers and continues
- Important for long training runs
- Requires checkpointing strategy
- Implemented in PyTorch Lightning, DeepSpeed
- Critical for multi-day training jobs

```python
# Use torch.distributed.elastic
# Automatically handles worker failures
```

---

## Best Practices Summary

### Prompt Fine-Tuning
1. **Start Simple**: Begin with clear, consistent prompt formats
2. **Quality > Quantity**: 100 good examples beat 1000 poor ones
3. **Monitor Metrics**: Track both automated and human evaluation
4. **Iterate Gradually**: Make incremental improvements
5. **Test Thoroughly**: Evaluate on diverse test cases
6. **Document Everything**: Keep records of experiments and results
7. **Validate Outputs**: Check for accuracy, safety, and relevance
8. **Consider Ethics**: Address bias, fairness, and safety concerns
9. **Optimize Efficiency**: Use techniques like LoRA for resource constraints
10. **Stay Updated**: Fine-tuning best practices evolve rapidly

### LLM Fine-Tuning
1. **Memory First**: Profile and optimize memory before scaling
2. **Start Small**: Test on subset before full dataset
3. **Use PEFT**: LoRA/QLoRA for most use cases
4. **Monitor Everything**: Loss, memory, throughput, quality
5. **Validate Early**: Check outputs after first epoch
6. **Save Checkpoints**: Regular saves prevent loss of progress
7. **Mixed Precision**: Use bf16 or fp16 for efficiency
8. **Batch Wisely**: Gradient accumulation for effective large batches
9. **Learning Rate**: Start conservative (1e-5 to 5e-5)
10. **Distributed Smart**: Use DDP for multi-GPU, FSDP for very large models
