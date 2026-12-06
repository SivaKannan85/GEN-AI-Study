# NLP (Natural Language Processing) - 100 Important Q&A

## Fundamentals of NLP

### Q1: What is Natural Language Processing (NLP)?
**Answer:** NLP is a subfield of artificial intelligence that focuses on enabling computers to understand, interpret, and generate human language. It combines computational linguistics, machine learning, and deep learning to process text and speech data. NLP powers applications like chatbots, translation systems, sentiment analysis, and text summarization.

```python
from langchain.llms import OpenAI
from langchain.prompts import PromptTemplate

# Basic NLP task using LangChain
llm = OpenAI(temperature=0.7)
prompt = PromptTemplate(
    input_variables=["text"],
    template="Analyze the sentiment of: {text}"
)
chain = prompt | llm
result = chain.invoke({"text": "I love this product!"})
print(result)
```

### Q2: What is tokenization and why is it important?
**Answer:** Tokenization is the process of breaking down text into smaller units called tokens (words, subwords, or characters). It's the first step in most NLP pipelines as it converts raw text into a format that models can process. Different tokenization strategies (word-level, subword, BPE) affect model performance and vocabulary size.

```python
from langchain.text_splitter import CharacterTextSplitter
from transformers import GPT2Tokenizer

# Using LangChain text splitter
text_splitter = CharacterTextSplitter(
    separator=" ",
    chunk_size=100,
    chunk_overlap=20
)
texts = text_splitter.split_text("Your long text here...")

# OpenAI tokenizer
tokenizer = GPT2Tokenizer.from_pretrained("gpt2")
tokens = tokenizer.encode("Hello, how are you?")
print(f"Tokens: {tokens}")
print(f"Decoded: {tokenizer.decode(tokens)}")
```

### Q3: What are embeddings in NLP?
**Answer:** Embeddings are dense vector representations of text that capture semantic meaning in a continuous space. Words or sentences with similar meanings have similar vector representations. They enable machines to understand context and relationships between words, making them fundamental for modern NLP tasks.

```python
from langchain.embeddings import OpenAIEmbeddings
from langchain.vectorstores import FAISS

# Create embeddings
embeddings = OpenAIEmbeddings()

# Embed documents
texts = [
    "The cat sits on the mat",
    "Dogs are loyal animals",
    "Machine learning is fascinating"
]

# Create vector store
vectorstore = FAISS.from_texts(texts, embeddings)
query = "feline on carpet"
docs = vectorstore.similarity_search(query, k=1)
print(docs[0].page_content)
```

### Q4: What is the difference between syntax and semantics?
**Answer:** Syntax refers to the grammatical structure and rules of language (how words are arranged), while semantics deals with meaning (what the words convey). Syntax focuses on form and structure, whereas semantics focuses on interpretation and understanding. Both are crucial for comprehensive NLP systems.

```python
from langchain.llms import OpenAI
from langchain.chains import LLMChain
from langchain.prompts import PromptTemplate

llm = OpenAI(temperature=0)

# Syntax analysis
syntax_prompt = PromptTemplate(
    template="Parse the syntax structure: {sentence}",
    input_variables=["sentence"]
)

# Semantic analysis
semantic_prompt = PromptTemplate(
    template="Explain the meaning: {sentence}",
    input_variables=["sentence"]
)

sentence = "Time flies like an arrow"
syntax_chain = LLMChain(llm=llm, prompt=syntax_prompt)
semantic_chain = LLMChain(llm=llm, prompt=semantic_prompt)

print(syntax_chain.run(sentence))
print(semantic_chain.run(sentence))
```

### Q5: What is stemming and lemmatization?
**Answer:** Stemming reduces words to their root form by removing suffixes (e.g., "running" → "run"), often using crude heuristics. Lemmatization uses vocabulary and morphological analysis to return the dictionary form (lemma) of a word. Lemmatization is more accurate but computationally expensive compared to stemming.

```python
from nltk.stem import PorterStemmer, WordNetLemmatizer
from nltk.tokenize import word_tokenize
import nltk

nltk.download('punkt', quiet=True)
nltk.download('wordnet', quiet=True)

stemmer = PorterStemmer()
lemmatizer = WordNetLemmatizer()

words = ["running", "runs", "ran", "easily", "fairly"]

print("Stemming:")
for word in words:
    print(f"{word} -> {stemmer.stem(word)}")

print("\nLemmatization:")
for word in words:
    print(f"{word} -> {lemmatizer.lemmatize(word, pos='v')}")
```

### Q6: What are stop words and should we always remove them?
**Answer:** Stop words are common words (like "the", "is", "and") that appear frequently but carry little semantic meaning. Removing them can reduce noise and dimensionality in traditional NLP tasks. However, modern transformer models often benefit from keeping stop words as they provide contextual information.

```python
from langchain.text_splitter import RecursiveCharacterTextSplitter
import nltk
from nltk.corpus import stopwords

nltk.download('stopwords', quiet=True)
stop_words = set(stopwords.words('english'))

text = "This is an example sentence demonstrating stop words removal"

# Manual stop word removal
words = text.lower().split()
filtered = [w for w in words if w not in stop_words]
print(f"Original: {text}")
print(f"Filtered: {' '.join(filtered)}")

# LangChain preserves context
splitter = RecursiveCharacterTextSplitter(chunk_size=100)
chunks = splitter.split_text(text)
print(f"LangChain chunks: {chunks}")
```

### Q7: What is Part-of-Speech (POS) tagging?
**Answer:** POS tagging is the process of assigning grammatical categories (noun, verb, adjective, etc.) to each word in a sentence. It helps in understanding sentence structure and word relationships. POS tags are crucial for tasks like named entity recognition, parsing, and information extraction.

```python
import nltk
from nltk import pos_tag, word_tokenize

nltk.download('averaged_perceptron_tagger', quiet=True)
nltk.download('punkt', quiet=True)

sentence = "The quick brown fox jumps over the lazy dog"
tokens = word_tokenize(sentence)
pos_tags = pos_tag(tokens)

print("Word\t\tPOS Tag")
print("-" * 30)
for word, tag in pos_tags:
    print(f"{word}\t\t{tag}")

# Filter only nouns
nouns = [word for word, tag in pos_tags if tag.startswith('NN')]
print(f"\nNouns: {nouns}")
```

### Q8: What is Named Entity Recognition (NER)?
**Answer:** NER identifies and classifies named entities (people, organizations, locations, dates, etc.) in text. It extracts structured information from unstructured text, enabling applications like information retrieval, question answering, and knowledge graph construction. Modern NER systems use deep learning models for high accuracy.

```python
from langchain.llms import OpenAI
from langchain.prompts import PromptTemplate
from langchain.chains import LLMChain

llm = OpenAI(temperature=0)

ner_prompt = PromptTemplate(
    template="""Extract named entities from the text and classify them:
Text: {text}

Format: Entity - Type
""",
    input_variables=["text"]
)

chain = LLMChain(llm=llm, prompt=ner_prompt)

text = "Apple Inc. CEO Tim Cook announced new products in Cupertino on September 15th"
result = chain.run(text)
print(result)
```

### Q9: What is dependency parsing?
**Answer:** Dependency parsing analyzes grammatical structure by establishing relationships between words, showing which words modify or depend on others. It creates a tree structure where edges represent syntactic dependencies. This helps in understanding sentence meaning, question answering, and information extraction tasks.

```python
import nltk
from nltk import word_tokenize, pos_tag
from nltk.parse import DependencyGraph

nltk.download('punkt', quiet=True)
nltk.download('averaged_perceptron_tagger', quiet=True)

# Using LLM for dependency parsing
from langchain.llms import OpenAI
from langchain.prompts import PromptTemplate

llm = OpenAI(temperature=0)
prompt = PromptTemplate(
    template="Show dependency parse tree: {sentence}",
    input_variables=["sentence"]
)

chain = prompt | llm
result = chain.invoke({
    "sentence": "The cat sat on the mat"
})
print(result)
```

### Q10: What is sentiment analysis?
**Answer:** Sentiment analysis determines the emotional tone or opinion expressed in text (positive, negative, neutral). It's widely used in social media monitoring, customer feedback analysis, and brand reputation management. Modern approaches use transformer models fine-tuned on sentiment datasets for nuanced emotion detection.

```python
from langchain.llms import OpenAI
from langchain.prompts import PromptTemplate
from langchain.output_parsers import StructuredOutputParser
from langchain.output_parsers import ResponseSchema

llm = OpenAI(temperature=0)

# Define output schema
response_schemas = [
    ResponseSchema(name="sentiment", description="positive, negative, or neutral"),
    ResponseSchema(name="score", description="confidence score 0-1"),
    ResponseSchema(name="reason", description="brief explanation")
]

parser = StructuredOutputParser.from_response_schemas(response_schemas)
prompt = PromptTemplate(
    template="Analyze sentiment:\n{format_instructions}\n{text}",
    input_variables=["text"],
    partial_variables={"format_instructions": parser.get_format_instructions()}
)

text = "This product exceeded my expectations!"
result = llm(prompt.format(text=text))
print(result)
```

## Text Preprocessing

### Q11: What is text normalization?
**Answer:** Text normalization converts text to a standard format by handling variations like case, punctuation, numbers, and special characters. It includes lowercasing, removing accents, expanding contractions, and converting numbers to words. Normalization reduces vocabulary size and improves model consistency across different text sources.

```python
import re
import unicodedata

def normalize_text(text):
    # Lowercase
    text = text.lower()
    # Remove accents
    text = unicodedata.normalize('NFKD', text)
    text = text.encode('ascii', 'ignore').decode('utf-8')
    # Remove special characters
    text = re.sub(r'[^a-z0-9\s]', '', text)
    # Remove extra whitespace
    text = ' '.join(text.split())
    return text

text = "Café's SPECIAL offer: 50% OFF!!!"
normalized = normalize_text(text)
print(f"Original: {text}")
print(f"Normalized: {normalized}")
```

### Q12: What is n-gram and why is it useful?
**Answer:** N-grams are contiguous sequences of n items (words or characters) from text. Unigrams (1-gram), bigrams (2-gram), and trigrams (3-gram) capture local word patterns and context. They're used in language modeling, feature extraction, and text generation to understand word co-occurrence patterns.

```python
from nltk import ngrams
from collections import Counter
import nltk

nltk.download('punkt', quiet=True)

text = "Natural language processing is fascinating and powerful"
tokens = text.lower().split()

# Generate n-grams
unigrams = list(ngrams(tokens, 1))
bigrams = list(ngrams(tokens, 2))
trigrams = list(ngrams(tokens, 3))

print("Bigrams:")
for bg in bigrams:
    print(bg)

print("\nTrigrams:")
for tg in trigrams:
    print(tg)

# Frequency analysis
bigram_freq = Counter(bigrams)
print(f"\nMost common: {bigram_freq.most_common(3)}")
```

### Q13: What is TF-IDF and how does it work?
**Answer:** TF-IDF (Term Frequency-Inverse Document Frequency) measures word importance in documents. TF counts word frequency in a document, while IDF downweights common words across documents. The product highlights distinctive words that characterize documents, making it useful for information retrieval and document similarity.

```python
from sklearn.feature_extraction.text import TfidfVectorizer
import pandas as pd

documents = [
    "Machine learning is a subset of AI",
    "Deep learning uses neural networks",
    "Natural language processing is part of AI",
    "AI and machine learning are transforming industries"
]

vectorizer = TfidfVectorizer()
tfidf_matrix = vectorizer.fit_transform(documents)

# Display results
feature_names = vectorizer.get_feature_names_out()
df = pd.DataFrame(
    tfidf_matrix.toarray(),
    columns=feature_names
)
print(df)
```

### Q14: What is Bag of Words (BoW)?
**Answer:** Bag of Words represents text as an unordered collection of words, disregarding grammar and word order but keeping frequency. Each document becomes a vector where each dimension represents a word from the vocabulary. While simple and effective for some tasks, BoW loses semantic and contextual information.

```python
from sklearn.feature_extraction.text import CountVectorizer
import pandas as pd

documents = [
    "I love machine learning",
    "Machine learning is awesome",
    "Deep learning rocks"
]

vectorizer = CountVectorizer()
bow_matrix = vectorizer.fit_transform(documents)

# Display vocabulary and vectors
vocab = vectorizer.get_feature_names_out()
df = pd.DataFrame(bow_matrix.toarray(), columns=vocab)
print("Vocabulary:", vocab)
print("\nBoW Matrix:")
print(df)
```

### Q15: What is the difference between one-hot encoding and embeddings?
**Answer:** One-hot encoding represents each word as a sparse binary vector with one dimension per vocabulary word, treating all words as equally distant. Embeddings are dense, low-dimensional vectors that capture semantic relationships, where similar words have similar vectors. Embeddings are more efficient and semantically meaningful.

```python
import numpy as np
from langchain.embeddings import OpenAIEmbeddings

# One-hot encoding
vocab = ["cat", "dog", "bird"]
word = "cat"
one_hot = np.zeros(len(vocab))
one_hot[vocab.index(word)] = 1
print(f"One-hot for '{word}': {one_hot}")

# Dense embeddings
embeddings = OpenAIEmbeddings()
words = ["cat", "dog", "bird"]

for w in words:
    embedding = embeddings.embed_query(w)
    print(f"\n{w} embedding (first 5 dims): {embedding[:5]}")
    print(f"Dimensions: {len(embedding)}")
```

### Q16: What is word segmentation?
**Answer:** Word segmentation splits continuous text into individual words, crucial for languages without explicit word boundaries (Chinese, Japanese, Thai). It identifies word boundaries in unsegmented text or compounds. Techniques range from dictionary-based approaches to statistical and neural models.

```python
from langchain.llms import OpenAI
from langchain.prompts import PromptTemplate

llm = OpenAI(temperature=0)

# Segment compound words or continuous text
prompt = PromptTemplate(
    template="""Segment the following text into words:
Text: {text}
Provide the segmented version:""",
    input_variables=["text"]
)

chain = prompt | llm

# Example with compounds
texts = [
    "machinelearning",
    "naturallanguageprocessing"
]

for text in texts:
    result = chain.invoke({"text": text})
    print(f"{text} -> {result}")
```

### Q17: What is text cleaning and what does it involve?
**Answer:** Text cleaning removes noise and irrelevant information from raw text, including HTML tags, URLs, emails, special characters, extra whitespace, and formatting artifacts. Proper cleaning improves model performance by reducing noise and focusing on meaningful content. The extent of cleaning depends on the specific task.

```python
import re

def clean_text(text):
    # Remove URLs
    text = re.sub(r'http\S+|www\S+', '', text)
    # Remove emails
    text = re.sub(r'\S+@\S+', '', text)
    # Remove HTML tags
    text = re.sub(r'<.*?>', '', text)
    # Remove special characters but keep spaces
    text = re.sub(r'[^a-zA-Z0-9\s]', '', text)
    # Remove extra whitespace
    text = ' '.join(text.split())
    return text

dirty_text = """
Check out https://example.com for more!
Contact: info@example.com
<p>This is <b>HTML</b></p> #special @chars!!!
"""

clean = clean_text(dirty_text)
print(f"Cleaned: {clean}")
```

### Q18: What is case folding vs lowercasing?
**Answer:** Lowercasing simply converts all characters to lowercase, while case folding is a more aggressive normalization that handles special Unicode characters and language-specific rules. Case folding is preferred for case-insensitive matching across different languages and character sets, providing better internationalization support.

```python
# Lowercasing vs Case Folding
text_samples = [
    "HELLO World",
    "Straße",  # German
    "İstanbul",  # Turkish
]

print("Text\t\tLower\t\tCasefold")
print("-" * 50)
for text in text_samples:
    lower = text.lower()
    folded = text.casefold()
    print(f"{text}\t\t{lower}\t\t{folded}")

# For matching
search = "STRASSE"
target = "Straße"
print(f"\nLower match: {search.lower() == target.lower()}")
print(f"Casefold match: {search.casefold() == target.casefold()}")
```

### Q19: What is Unicode normalization?
**Answer:** Unicode normalization standardizes text representation by converting different byte sequences that represent the same character into a single canonical form. Forms include NFC (composed), NFD (decomposed), NFKC, and NFKD (compatibility). This ensures consistent text processing and comparison across different systems.

```python
import unicodedata

# Same character, different representations
text1 = "café"  # é as single character
text2 = "café"  # e + combining accent

print(f"Equal: {text1 == text2}")
print(f"Length: {len(text1)} vs {len(text2)}")

# Normalize
nfc1 = unicodedata.normalize('NFC', text1)
nfc2 = unicodedata.normalize('NFC', text2)
print(f"\nNFC Equal: {nfc1 == nfc2}")

nfd1 = unicodedata.normalize('NFD', text1)
nfd2 = unicodedata.normalize('NFD', text2)
print(f"NFD Equal: {nfd1 == nfd2}")
print(f"NFD Length: {len(nfd1)}")
```

### Q20: What is sentence segmentation?
**Answer:** Sentence segmentation (sentence boundary detection) divides text into individual sentences, identifying where one sentence ends and another begins. It's challenging due to abbreviations, decimals, and ellipsis that use periods. Accurate segmentation is crucial for downstream NLP tasks like parsing and translation.

```python
from langchain.text_splitter import RecursiveCharacterTextSplitter
import nltk
from nltk.tokenize import sent_tokenize

nltk.download('punkt', quiet=True)

text = """
Dr. Smith works at U.S. Labs. He researches AI.
The project costs $2.5M. It's fascinating!
What do you think? Let's discuss.
"""

# NLTK sentence tokenization
sentences = sent_tokenize(text)
print("NLTK Segmentation:")
for i, sent in enumerate(sentences, 1):
    print(f"{i}. {sent.strip()}")

# LangChain approach
splitter = RecursiveCharacterTextSplitter(
    separators=["\n\n", "\n", ". ", "! ", "? "],
    chunk_size=100
)
chunks = splitter.split_text(text)
print(f"\nLangChain chunks: {len(chunks)}")
```

## Language Models

### Q21: What is a language model?
**Answer:** A language model predicts the probability of word sequences, learning patterns and structure from text data. It can generate text, complete sentences, and estimate likelihood of phrases. Modern language models (GPT, BERT) use neural networks to capture complex linguistic patterns and context.

```python
from langchain.llms import OpenAI
from langchain.prompts import PromptTemplate
from langchain.chains import LLMChain

llm = OpenAI(temperature=0.7, max_tokens=50)

# Language modeling task
prompt = PromptTemplate(
    template="Complete the sentence: {text}",
    input_variables=["text"]
)

chain = LLMChain(llm=llm, prompt=prompt)

incomplete_sentences = [
    "The future of artificial intelligence",
    "Machine learning models can"
]

for sentence in incomplete_sentences:
    result = chain.run(sentence)
    print(f"Input: {sentence}")
    print(f"Completion: {result}\n")
```

### Q22: What is the difference between autoregressive and autoencoding models?
**Answer:** Autoregressive models (GPT) generate text left-to-right, predicting next tokens based on previous context, ideal for text generation. Autoencoding models (BERT) use bidirectional context through masking, better for understanding tasks like classification. Each architecture optimizes for different objectives and use cases.

```python
from langchain.llms import OpenAI
from langchain.prompts import PromptTemplate

# Autoregressive (GPT-style)
gpt_llm = OpenAI(model_name="gpt-3.5-turbo-instruct", temperature=0.7)

generation_prompt = PromptTemplate(
    template="Continue this story: {start}",
    input_variables=["start"]
)

# Autoencoding-style task (classification)
classification_prompt = PromptTemplate(
    template="Classify sentiment as positive/negative: {text}",
    input_variables=["text"]
)

# Generation (autoregressive strength)
story = generation_prompt.format(start="Once upon a time")
print("Generation:", gpt_llm(story))

# Understanding (autoencoding-style task)
sentiment = classification_prompt.format(text="I love this!")
print("Classification:", gpt_llm(sentiment))
```

### Q23: What is transfer learning in NLP?
**Answer:** Transfer learning uses pre-trained models on large corpora and fine-tunes them for specific tasks, reducing training time and data requirements. Models learn general language understanding from massive datasets, then adapt to domain-specific tasks. This approach has revolutionized NLP, making state-of-the-art results accessible.

```python
from langchain.llms import OpenAI
from langchain.prompts import FewShotPromptTemplate, PromptTemplate

# Base model (pre-trained)
llm = OpenAI(temperature=0)

# Few-shot learning (fine-tuning alternative)
examples = [
    {"input": "This movie is amazing!", "output": "positive"},
    {"input": "Terrible experience", "output": "negative"},
]

example_prompt = PromptTemplate(
    input_variables=["input", "output"],
    template="Input: {input}\nSentiment: {output}"
)

prompt = FewShotPromptTemplate(
    examples=examples,
    example_prompt=example_prompt,
    prefix="Classify sentiment:",
    suffix="Input: {input}\nSentiment:",
    input_variables=["input"]
)

result = llm(prompt.format(input="Great product!"))
print(result)
```

### Q24: What is perplexity in language models?
**Answer:** Perplexity measures how well a language model predicts a sample, representing the model's uncertainty. Lower perplexity indicates better prediction and understanding of the language. It's calculated as the exponentiated average negative log-likelihood, commonly used to evaluate and compare language models.

```python
import numpy as np
from langchain.llms import OpenAI
from langchain.callbacks import get_openai_callback

llm = OpenAI(temperature=0)

def estimate_perplexity(text, llm):
    """Simplified perplexity estimation"""
    words = text.split()
    total_log_prob = 0

    # Score likelihood (simplified)
    prompt = f"Rate how natural this text is (0-1): {text}"
    with get_openai_callback() as cb:
        score = llm(prompt)

    # In practice, use model's actual log probabilities
    # This is a simplified demonstration
    print(f"Text: {text}")
    print(f"Naturalness score: {score}")
    return score

texts = [
    "The cat sat on the mat",
    "Mat the on sat cat the"  # Unnatural
]

for text in texts:
    estimate_perplexity(text, llm)
    print()
```

### Q25: What is few-shot learning in NLP?
**Answer:** Few-shot learning enables models to perform tasks with minimal examples (few shots) rather than extensive training data. Models leverage pre-trained knowledge and learn from a handful of demonstrations. This is powerful for adapting to new tasks quickly without fine-tuning.

```python
from langchain.prompts import FewShotPromptTemplate, PromptTemplate
from langchain.llms import OpenAI

llm = OpenAI(temperature=0)

# Define examples
examples = [
    {
        "question": "What's 2+2?",
        "answer": "Let's think step by step:\n2 + 2 = 4"
    },
    {
        "question": "What's 5*3?",
        "answer": "Let's think step by step:\n5 * 3 = 15"
    }
]

example_prompt = PromptTemplate(
    input_variables=["question", "answer"],
    template="Q: {question}\nA: {answer}"
)

few_shot_prompt = FewShotPromptTemplate(
    examples=examples,
    example_prompt=example_prompt,
    prefix="Answer math questions:",
    suffix="Q: {input}\nA:",
    input_variables=["input"]
)

result = llm(few_shot_prompt.format(input="What's 7*8?"))
print(result)
```

### Q26: What is prompt engineering?
**Answer:** Prompt engineering crafts input prompts to elicit desired outputs from language models. It involves designing instructions, providing examples, and structuring context to guide model behavior. Effective prompting can dramatically improve results without model retraining, making it crucial for working with LLMs.

```python
from langchain.prompts import PromptTemplate
from langchain.llms import OpenAI

llm = OpenAI(temperature=0.7)

# Poor prompt
poor_prompt = "Write about AI"

# Engineered prompt
good_prompt = PromptTemplate(
    template="""Write a technical explanation about {topic}.
Requirements:
- Use clear, concise language
- Include practical examples
- Target audience: {audience}
- Length: {length} words

Topic: {topic}
""",
    input_variables=["topic", "audience", "length"]
)

# Compare results
print("Poor prompt result:")
print(llm(poor_prompt))

print("\n\nEngineered prompt result:")
print(llm(good_prompt.format(
    topic="AI", audience="beginners", length="100"
)))
```

### Q27: What is temperature in language model generation?
**Answer:** Temperature controls randomness in text generation by scaling logits before sampling. Low temperature (0-0.3) makes output deterministic and focused, while high temperature (0.7-1.0) increases creativity and diversity. Temperature affects the probability distribution over next-token predictions.

```python
from langchain.llms import OpenAI
from langchain.prompts import PromptTemplate

prompt = PromptTemplate(
    template="Write a creative story opening: {theme}",
    input_variables=["theme"]
)

theme = "a mysterious forest"

# Low temperature - deterministic
llm_low = OpenAI(temperature=0.2)
result_low = llm_low(prompt.format(theme=theme))

# High temperature - creative
llm_high = OpenAI(temperature=0.9)
result_high = llm_high(prompt.format(theme=theme))

print("Low temperature (0.2):")
print(result_low)
print("\nHigh temperature (0.9):")
print(result_high)
```

### Q28: What is top-k and top-p sampling?
**Answer:** Top-k sampling restricts next-token selection to the k most likely tokens, reducing randomness. Top-p (nucleus) sampling chooses from the smallest set of tokens whose cumulative probability exceeds p. These strategies balance creativity and coherence by controlling the diversity of generated text.

```python
from langchain.llms import OpenAI
from langchain.prompts import PromptTemplate

prompt = PromptTemplate(
    template="Complete: {text}",
    input_variables=["text"]
)

text = "The future of AI is"

# Using OpenAI with different parameters
# Note: OpenAI API uses different parameter names
llm_focused = OpenAI(
    temperature=0.7,
    top_p=0.1,  # Focused sampling
    max_tokens=30
)

llm_diverse = OpenAI(
    temperature=0.7,
    top_p=0.9,  # Diverse sampling
    max_tokens=30
)

print("Focused (top_p=0.1):")
print(llm_focused(prompt.format(text=text)))

print("\nDiverse (top_p=0.9):")
print(llm_diverse(prompt.format(text=text)))
```

### Q29: What is beam search?
**Answer:** Beam search is a heuristic search algorithm that explores multiple generation paths simultaneously, keeping the top-k most probable sequences at each step. Unlike greedy search (keeping only best path), beam search balances exploration and exploitation, often producing higher-quality outputs for tasks like translation and summarization.

```python
from langchain.llms import OpenAI
from langchain.prompts import PromptTemplate

llm = OpenAI(temperature=0, max_tokens=50)

# Simulate beam search by generating multiple candidates
prompt = PromptTemplate(
    template="""Generate {n} different completions for:
"{text}"

Number each completion:""",
    input_variables=["text", "n"]
)

text = "The key to successful machine learning"
n_beams = 3

result = llm(prompt.format(text=text, n=n_beams))
print(f"Beam search (k={n_beams}) candidates:")
print(result)

# In practice, models use beam search internally
# This demonstrates the concept of exploring multiple paths
```

### Q30: What is zero-shot learning?
**Answer:** Zero-shot learning enables models to perform tasks without any training examples for that specific task, relying solely on pre-trained knowledge and task description. Models generalize from their training to handle new tasks based on natural language instructions. This demonstrates strong language understanding and task adaptation.

```python
from langchain.llms import OpenAI
from langchain.prompts import PromptTemplate

llm = OpenAI(temperature=0)

# Zero-shot classification
zero_shot_prompt = PromptTemplate(
    template="""Classify the following text into one of these categories: {categories}

Text: {text}
Category:""",
    input_variables=["categories", "text"]
)

# No examples provided, pure zero-shot
result = llm(zero_shot_prompt.format(
    categories="Technology, Sports, Politics, Entertainment",
    text="The new iPhone features an advanced AI chip"
))

print("Zero-shot classification result:")
print(result)

# Zero-shot translation
translation_prompt = "Translate to French: Hello, how are you?"
print("\nZero-shot translation:")
print(llm(translation_prompt))
```

## Advanced NLP Concepts

### Q31: What is attention mechanism in NLP?
**Answer:** Attention mechanisms allow models to focus on relevant parts of input when processing sequences, weighing importance of different tokens dynamically. Self-attention computes relationships between all positions in a sequence. Attention is fundamental to transformers, enabling models to capture long-range dependencies and context.

```python
from langchain.llms import OpenAI
from langchain.prompts import PromptTemplate

llm = OpenAI(temperature=0)

# Demonstrate attention concept
prompt = PromptTemplate(
    template="""In the sentence: "{sentence}"
Which words should we pay attention to for understanding the word "{target_word}"?
Explain the key relationships:""",
    input_variables=["sentence", "target_word"]
)

sentence = "The cat that chased the mouse sat on the mat"
target = "sat"

result = llm(prompt.format(sentence=sentence, target_word=target))
print(f"Attention analysis for '{target}':")
print(result)
```

### Q32: What is the transformer architecture?
**Answer:** Transformers use self-attention mechanisms to process sequences in parallel, unlike sequential RNNs. They consist of encoder-decoder structures with multi-head attention, positional encoding, and feed-forward layers. Transformers revolutionized NLP by handling long-range dependencies efficiently and enabling massive parallelization during training.

```python
from langchain.llms import OpenAI
from langchain.chat_models import ChatOpenAI
from langchain.prompts import ChatPromptTemplate

# Modern transformers (GPT-based)
llm = ChatOpenAI(model="gpt-3.5-turbo", temperature=0)

messages = ChatPromptTemplate.from_messages([
    ("system", "You are a helpful AI that explains concepts clearly."),
    ("user", "Explain how transformers process: {text}")
])

chain = messages | llm

result = chain.invoke({
    "text": "The cat sat on the mat"
})

print("Transformer processing explanation:")
print(result.content)
```

### Q33: What is BERT and how does it work?
**Answer:** BERT (Bidirectional Encoder Representations from Transformers) is a pre-trained model using masked language modeling and next sentence prediction. Unlike GPT, BERT is bidirectional, seeing context from both directions. It excels at understanding tasks like classification, NER, and question answering when fine-tuned.

```python
from langchain.embeddings import OpenAIEmbeddings
from langchain.prompts import PromptTemplate
from langchain.llms import OpenAI

# BERT-style task: Fill in the mask
llm = OpenAI(temperature=0)

mask_prompt = PromptTemplate(
    template="""Fill in the [MASK] token with the most appropriate word:

Sentence: {sentence}

The masked word is:""",
    input_variables=["sentence"]
)

sentences = [
    "The cat [MASK] on the mat",
    "Paris is the capital of [MASK]",
    "Machine [MASK] is a subset of AI"
]

for sent in sentences:
    result = llm(mask_prompt.format(sentence=sent))
    print(f"{sent} -> {result.strip()}")
```

### Q34: What is GPT and how does it differ from BERT?
**Answer:** GPT (Generative Pre-trained Transformer) is an autoregressive model trained to predict next tokens, making it excellent for text generation. Unlike BERT's bidirectional encoding, GPT uses unidirectional (left-to-right) attention. GPT excels at generation tasks while BERT is better for understanding and classification tasks.

```python
from langchain.llms import OpenAI
from langchain.prompts import PromptTemplate
from langchain.chains import LLMChain

# GPT-style generation
gpt_llm = OpenAI(model_name="gpt-3.5-turbo-instruct", temperature=0.7)

generation_prompt = PromptTemplate(
    template="Continue this text naturally: {start}",
    input_variables=["start"]
)

chain = LLMChain(llm=gpt_llm, prompt=generation_prompt)

starts = [
    "Machine learning is",
    "The benefits of AI include"
]

for start in starts:
    result = chain.run(start)
    print(f"Prompt: {start}")
    print(f"Generated: {result}\n")
```

### Q35: What is positional encoding?
**Answer:** Positional encoding adds information about token positions to embeddings, enabling transformers to understand sequence order. Since transformers process sequences in parallel without inherent order awareness, positional encodings inject position information. They use sinusoidal functions or learned embeddings to represent positions uniquely.

```python
import numpy as np
import matplotlib.pyplot as plt

def positional_encoding(seq_len, d_model):
    """Generate sinusoidal positional encoding"""
    pos = np.arange(seq_len)[:, np.newaxis]
    i = np.arange(d_model)[np.newaxis, :]

    angle_rates = 1 / np.power(10000, (2 * (i // 2)) / d_model)
    angle_rads = pos * angle_rates

    # Apply sin to even indices, cos to odd
    angle_rads[:, 0::2] = np.sin(angle_rads[:, 0::2])
    angle_rads[:, 1::2] = np.cos(angle_rads[:, 1::2])

    return angle_rads

# Example
pos_encoding = positional_encoding(seq_len=10, d_model=8)
print("Positional encoding shape:", pos_encoding.shape)
print("\nFirst 3 positions:")
print(pos_encoding[:3])
```

### Q36: What is seq2seq (sequence-to-sequence) modeling?
**Answer:** Seq2seq models map input sequences to output sequences of potentially different lengths, using encoder-decoder architecture. The encoder processes input into a context vector, which the decoder uses to generate output. Used for translation, summarization, and dialogue, seq2seq has evolved from RNNs to transformers.

```python
from langchain.llms import OpenAI
from langchain.prompts import PromptTemplate
from langchain.chains import LLMChain

llm = OpenAI(temperature=0)

# Seq2seq tasks
translation_prompt = PromptTemplate(
    template="Translate from {source_lang} to {target_lang}: {text}",
    input_variables=["source_lang", "target_lang", "text"]
)

summarization_prompt = PromptTemplate(
    template="Summarize this text in one sentence: {text}",
    input_variables=["text"]
)

# Translation (seq2seq)
trans_chain = LLMChain(llm=llm, prompt=translation_prompt)
translation = trans_chain.run(
    source_lang="English",
    target_lang="Spanish",
    text="Hello, how are you?"
)
print(f"Translation: {translation}")

# Summarization (seq2seq)
summ_chain = LLMChain(llm=llm, prompt=summarization_prompt)
summary = summ_chain.run(
    text="Machine learning is a subset of AI..."
)
print(f"Summary: {summary}")
```

### Q37: What is the difference between encoder-only, decoder-only, and encoder-decoder models?
**Answer:** Encoder-only models (BERT) excel at understanding and classification by processing bidirectional context. Decoder-only models (GPT) generate text autoregressively, ideal for completion tasks. Encoder-decoder models (T5, BART) combine both for sequence transformation tasks like translation and summarization.

```python
from langchain.llms import OpenAI
from langchain.chat_models import ChatOpenAI
from langchain.prompts import PromptTemplate

# Decoder-only (GPT) - generation
decoder_llm = OpenAI(model="gpt-3.5-turbo-instruct", temperature=0.7)
gen_prompt = "Write a creative story about AI:"
generation = decoder_llm(gen_prompt)
print("Decoder-only (generation):")
print(generation[:100] + "...\n")

# Encoder-decoder style task - transformation
chat_llm = ChatOpenAI(temperature=0)
transform_prompt = "Translate to French: The cat is on the mat"
translation = chat_llm.predict(transform_prompt)
print("Encoder-decoder (translation):")
print(translation)

# Encoder-only style - classification
class_prompt = "Classify sentiment (pos/neg): I love this!"
classification = chat_llm.predict(class_prompt)
print("\nEncoder-only style (classification):")
print(classification)
```

### Q38: What is fine-tuning vs prompt tuning?
**Answer:** Fine-tuning updates model weights on task-specific data, requiring computational resources but achieving high performance. Prompt tuning keeps model frozen and optimizes continuous prompts (soft prompts), being parameter-efficient. Prompt tuning is faster and cheaper while fine-tuning offers maximum customization.

```python
from langchain.llms import OpenAI
from langchain.prompts import PromptTemplate, FewShotPromptTemplate

llm = OpenAI(temperature=0)

# Prompt tuning approach (no model update)
examples = [
    {"input": "Great product!", "output": "positive"},
    {"input": "Terrible service", "output": "negative"},
    {"input": "Absolutely amazing", "output": "positive"}
]

example_template = PromptTemplate(
    input_variables=["input", "output"],
    template="Review: {input}\nSentiment: {output}"
)

few_shot_prompt = FewShotPromptTemplate(
    examples=examples,
    example_prompt=example_template,
    suffix="Review: {input}\nSentiment:",
    input_variables=["input"]
)

# Prompt tuning in action
result = llm(few_shot_prompt.format(input="Pretty good"))
print("Prompt tuning result:", result)
print("\nNote: Fine-tuning would update model weights")
```

### Q39: What is chain-of-thought prompting?
**Answer:** Chain-of-thought prompting encourages models to show intermediate reasoning steps before final answers, improving performance on complex reasoning tasks. By demonstrating step-by-step thinking in examples or instructions, models generate more accurate and interpretable responses, particularly for math and logical reasoning.

```python
from langchain.llms import OpenAI
from langchain.prompts import PromptTemplate

llm = OpenAI(temperature=0)

# Without chain-of-thought
simple_prompt = "What is 25% of 80?"
simple_result = llm(simple_prompt)

# With chain-of-thought
cot_prompt = PromptTemplate(
    template="""Solve this step by step:
{question}

Let's think through this:
1) First, identify what we need to find
2) Then, show the calculation
3) Finally, state the answer

Solution:""",
    input_variables=["question"]
)

cot_result = llm(cot_prompt.format(question="What is 25% of 80?"))

print("Simple prompt:", simple_result)
print("\nChain-of-thought:")
print(cot_result)
```

### Q40: What is retrieval-augmented generation (RAG)?
**Answer:** RAG combines retrieval systems with generative models by fetching relevant documents from a knowledge base and using them as context for generation. This grounds responses in factual information, reduces hallucinations, and allows models to access up-to-date or domain-specific knowledge without retraining.

```python
from langchain.embeddings import OpenAIEmbeddings
from langchain.vectorstores import FAISS
from langchain.chains import RetrievalQA
from langchain.llms import OpenAI

# Create knowledge base
documents = [
    "Python is a high-level programming language.",
    "LangChain is a framework for LLM applications.",
    "Machine learning requires data and algorithms.",
    "Neural networks mimic biological neurons."
]

embeddings = OpenAIEmbeddings()
vectorstore = FAISS.from_texts(documents, embeddings)

# Create RAG chain
llm = OpenAI(temperature=0)
qa_chain = RetrievalQA.from_chain_type(
    llm=llm,
    retriever=vectorstore.as_retriever(),
    return_source_documents=True
)

query = "What is LangChain?"
result = qa_chain({"query": query})
print(f"Answer: {result['result']}")
print(f"Source: {result['source_documents'][0].page_content}")
```

## Text Classification

### Q41: What is text classification?
**Answer:** Text classification assigns predefined categories to text documents based on their content. Applications include spam detection, sentiment analysis, topic categorization, and intent recognition. Modern approaches use transformer models fine-tuned on labeled data, achieving high accuracy across diverse domains.

```python
from langchain.llms import OpenAI
from langchain.prompts import PromptTemplate
from langchain.output_parsers import StructuredOutputParser, ResponseSchema

llm = OpenAI(temperature=0)

# Define classification schema
schemas = [
    ResponseSchema(name="category", description="The predicted category"),
    ResponseSchema(name="confidence", description="Confidence score 0-1")
]

parser = StructuredOutputParser.from_response_schemas(schemas)

prompt = PromptTemplate(
    template="""Classify this text into: Sports, Technology, Politics
{format_instructions}
Text: {text}""",
    input_variables=["text"],
    partial_variables={"format_instructions": parser.get_format_instructions()}
)

text = "Apple releases new iPhone with advanced AI chip"
result = llm(prompt.format(text=text))
print(result)
```

### Q42: What is multi-label vs multi-class classification?
**Answer:** Multi-class classification assigns exactly one label from multiple classes to each instance (e.g., topic categorization). Multi-label classification can assign multiple labels to a single instance (e.g., a movie can be both "action" and "thriller"). Multi-label problems are more complex and require different evaluation metrics.

```python
from langchain.llms import OpenAI
from langchain.prompts import PromptTemplate

llm = OpenAI(temperature=0)

# Multi-class (one label)
multiclass_prompt = PromptTemplate(
    template="""Classify into ONE category: {categories}
Text: {text}
Category:""",
    input_variables=["categories", "text"]
)

# Multi-label (multiple labels)
multilabel_prompt = PromptTemplate(
    template="""Assign ALL applicable labels: {labels}
Text: {text}
Labels (comma-separated):""",
    input_variables=["labels", "text"]
)

text = "This action-packed thriller features amazing special effects"

multiclass = llm(multiclass_prompt.format(
    categories="Action, Drama, Comedy",
    text=text
))
multilabel = llm(multilabel_prompt.format(
    labels="Action, Thriller, Drama, Comedy, Sci-Fi",
    text=text
))

print(f"Multi-class: {multiclass}")
print(f"Multi-label: {multilabel}")
```

### Q43: What is zero-shot text classification?
**Answer:** Zero-shot text classification categorizes text into classes without training examples for those specific classes. Models use natural language descriptions of categories and semantic understanding to predict labels. This enables flexible classification without labeled data for every possible category.

```python
from langchain.llms import OpenAI
from langchain.prompts import PromptTemplate

llm = OpenAI(temperature=0)

# Zero-shot classification with descriptions
prompt = PromptTemplate(
    template="""Given these category descriptions:
{category_descriptions}

Classify this text: "{text}"

Most appropriate category:""",
    input_variables=["category_descriptions", "text"]
)

categories = """
- Medical: Health, diseases, treatments, medicine
- Legal: Laws, courts, regulations, contracts
- Technology: Software, hardware, AI, programming
- Finance: Money, stocks, banking, investments
"""

text = "New AI algorithm detects cancer with 95% accuracy"

result = llm(prompt.format(
    category_descriptions=categories,
    text=text
))

print(f"Classification: {result}")
```

### Q44: What is intent classification in conversational AI?
**Answer:** Intent classification identifies user goals or intentions from their utterances in dialogue systems. It determines what action users want to perform (e.g., "book_flight", "check_weather", "cancel_order"). Accurate intent classification is crucial for chatbots and virtual assistants to route requests appropriately.

```python
from langchain.llms import OpenAI
from langchain.prompts import PromptTemplate

llm = OpenAI(temperature=0)

intent_prompt = PromptTemplate(
    template="""Classify the user intent:

Possible intents:
- greeting
- booking_request
- cancellation
- information_query
- complaint

User message: "{message}"
Intent:""",
    input_variables=["message"]
)

messages = [
    "Hi, how are you?",
    "I want to book a flight to Paris",
    "How do I cancel my subscription?",
    "This service is terrible!"
]

for msg in messages:
    intent = llm(intent_prompt.format(message=msg))
    print(f"Message: {msg}")
    print(f"Intent: {intent.strip()}\n")
```

### Q45: What is topic modeling?
**Answer:** Topic modeling discovers abstract topics in document collections using unsupervised learning. Algorithms like LDA (Latent Dirichlet Allocation) identify word clusters representing topics. Each document is a mixture of topics, and each topic is a distribution over words. Useful for organizing and exploring large text corpora.

```python
from langchain.llms import OpenAI
from langchain.prompts import PromptTemplate

llm = OpenAI(temperature=0)

# LLM-based topic modeling
topic_prompt = PromptTemplate(
    template="""Identify the main topics in these documents:

{documents}

List the top {n} topics and keywords for each:""",
    input_variables=["documents", "n"]
)

documents = """
1. "Machine learning models require training data"
2. "Neural networks use backpropagation"
3. "Stock markets fluctuate based on economy"
4. "Investment portfolios need diversification"
5. "Deep learning achieves state-of-the-art results"
"""

result = llm(topic_prompt.format(documents=documents, n=3))
print("Discovered topics:")
print(result)
```

### Q46: What are precision, recall, and F1-score?
**Answer:** Precision measures the accuracy of positive predictions (true positives / predicted positives). Recall measures coverage of actual positives (true positives / actual positives). F1-score is the harmonic mean of precision and recall, balancing both metrics. These are essential for evaluating classification models.

```python
from sklearn.metrics import precision_recall_fscore_support
import numpy as np

# Example classification results
y_true = np.array([1, 1, 0, 1, 0, 1, 0, 0])
y_pred = np.array([1, 0, 0, 1, 0, 1, 1, 0])

precision, recall, f1, _ = precision_recall_fscore_support(
    y_true, y_pred, average='binary'
)

print(f"Precision: {precision:.3f}")
print(f"Recall: {recall:.3f}")
print(f"F1-score: {f1:.3f}")

# Interpretation
print(f"\nInterpretation:")
print(f"- Model correctly identified {precision*100:.1f}% of predicted positives")
print(f"- Model found {recall*100:.1f}% of all actual positives")
print(f"- F1 balances both: {f1*100:.1f}%")
```

### Q47: What is confusion matrix?
**Answer:** A confusion matrix visualizes classification performance by showing true positives, true negatives, false positives, and false negatives. It provides detailed insight into model errors and class-specific performance. The matrix helps identify if the model confuses specific classes and guides improvement strategies.

```python
from sklearn.metrics import confusion_matrix, classification_report
import numpy as np

# Sample predictions
y_true = ['cat', 'dog', 'cat', 'bird', 'dog', 'cat', 'bird', 'dog']
y_pred = ['cat', 'dog', 'dog', 'bird', 'dog', 'cat', 'cat', 'cat']

# Compute confusion matrix
cm = confusion_matrix(y_true, y_pred, labels=['cat', 'dog', 'bird'])

print("Confusion Matrix:")
print("         Pred: cat  dog  bird")
labels = ['cat', 'dog', 'bird']
for i, label in enumerate(labels):
    print(f"True {label:4s}: {cm[i]}")

# Classification report
print("\nClassification Report:")
print(classification_report(y_true, y_pred))
```

### Q48: What is class imbalance and how to handle it?
**Answer:** Class imbalance occurs when training data has unequal distribution across classes, causing models to bias toward majority classes. Solutions include oversampling minorities, undersampling majorities, synthetic data generation (SMOTE), class weighting, and using appropriate evaluation metrics (F1, AUC-ROC instead of accuracy).

```python
from sklearn.utils.class_weight import compute_class_weight
import numpy as np

# Imbalanced dataset
y_train = np.array([0]*90 + [1]*10)  # 90% class 0, 10% class 1

# Compute class weights
classes = np.unique(y_train)
weights = compute_class_weight('balanced', classes=classes, y=y_train)

print(f"Class distribution: {np.bincount(y_train)}")
print(f"Class weights: {dict(zip(classes, weights))}")

# In LangChain with LLM
from langchain.llms import OpenAI
from langchain.prompts import PromptTemplate

llm = OpenAI(temperature=0)
prompt = PromptTemplate(
    template="""Handle class imbalance in this dataset:
Class 0: 900 samples
Class 1: 100 samples

Suggest 3 strategies:""",
    input_variables=[]
)

strategies = llm(prompt.format())
print(f"\nStrategies:\n{strategies}")
```

### Q49: What is the ROC curve and AUC?
**Answer:** ROC (Receiver Operating Characteristic) curve plots true positive rate vs false positive rate at various thresholds, showing classification performance across all thresholds. AUC (Area Under Curve) summarizes ROC into a single metric (0-1), where higher is better. AUC is robust to class imbalance.

```python
from sklearn.metrics import roc_curve, roc_auc_score
import numpy as np

# Sample probability predictions
y_true = np.array([0, 0, 1, 1, 0, 1, 1, 0])
y_scores = np.array([0.1, 0.4, 0.35, 0.8, 0.2, 0.9, 0.7, 0.3])

# Compute ROC curve
fpr, tpr, thresholds = roc_curve(y_true, y_scores)
auc_score = roc_auc_score(y_true, y_scores)

print(f"AUC Score: {auc_score:.3f}")
print("\nROC Points (sample):")
print("Threshold\tFPR\tTPR")
for i in range(0, len(thresholds), 2):
    print(f"{thresholds[i]:.2f}\t\t{fpr[i]:.3f}\t{tpr[i]:.3f}")

print(f"\nInterpretation: AUC={auc_score:.3f} means the model")
print(f"has {auc_score*100:.1f}% chance of ranking a random")
print(f"positive higher than a random negative.")
```

### Q50: What is cross-validation?
**Answer:** Cross-validation evaluates model performance by splitting data into k folds, training on k-1 folds and testing on the remaining fold, rotating through all folds. This provides robust performance estimates and reduces overfitting to a single train-test split. K-fold CV is standard practice for model evaluation.

```python
from sklearn.model_selection import cross_val_score
from sklearn.feature_extraction.text import TfidfVectorizer
from sklearn.naive_bayes import MultinomialNB
import numpy as np

# Sample text classification
texts = [
    "I love this product", "Great quality",
    "Terrible experience", "Very disappointing",
    "Excellent service", "Highly recommend",
    "Waste of money", "Not worth it"
]
labels = [1, 1, 0, 0, 1, 1, 0, 0]

# Vectorize
vectorizer = TfidfVectorizer()
X = vectorizer.fit_transform(texts)

# Cross-validation
clf = MultinomialNB()
scores = cross_val_score(clf, X, labels, cv=4)

print(f"Cross-validation scores: {scores}")
print(f"Mean accuracy: {scores.mean():.3f} (+/- {scores.std():.3f})")
print(f"\nThis gives more reliable estimate than single split")
```

## Information Extraction

### Q51: What is information extraction?
**Answer:** Information extraction automatically extracts structured information from unstructured text, identifying entities, relationships, and events. It transforms free text into databases or knowledge graphs. Key tasks include named entity recognition, relation extraction, and event extraction, essential for building knowledge bases.

```python
from langchain.llms import OpenAI
from langchain.prompts import PromptTemplate
from langchain.output_parsers import StructuredOutputParser, ResponseSchema

llm = OpenAI(temperature=0)

schemas = [
    ResponseSchema(name="person", description="Person names"),
    ResponseSchema(name="organization", description="Organizations"),
    ResponseSchema(name="location", description="Locations"),
    ResponseSchema(name="date", description="Dates mentioned")
]

parser = StructuredOutputParser.from_response_schemas(schemas)
prompt = PromptTemplate(
    template="Extract information:\n{format_instructions}\n\nText: {text}",
    input_variables=["text"],
    partial_variables={"format_instructions": parser.get_format_instructions()}
)

text = "Tim Cook announced Apple's new office in Austin on March 15th"
result = llm(prompt.format(text=text))
print(result)
```

### Q52: What is relation extraction?
**Answer:** Relation extraction identifies semantic relationships between entities in text (e.g., "founded_by", "located_in", "works_for"). It builds structured knowledge by connecting entities with typed relations. Used in knowledge graph construction, question answering, and biomedical text mining.

```python
from langchain.llms import OpenAI
from langchain.prompts import PromptTemplate

llm = OpenAI(temperature=0)

relation_prompt = PromptTemplate(
    template="""Extract relationships from the text:

Text: {text}

Format each relation as: (Entity1, Relation, Entity2)
Relations:""",
    input_variables=["text"]
)

texts = [
    "Steve Jobs founded Apple in 1976",
    "Paris is the capital of France",
    "Einstein developed the theory of relativity"
]

for text in texts:
    result = llm(relation_prompt.format(text=text))
    print(f"Text: {text}")
    print(f"Relations: {result.strip()}\n")
```

### Q53: What is coreference resolution?
**Answer:** Coreference resolution identifies when different expressions refer to the same entity (e.g., "John" and "he" referring to the same person). It clusters mentions of entities across text, crucial for understanding narrative flow and maintaining entity consistency in document understanding and summarization.

```python
from langchain.llms import OpenAI
from langchain.prompts import PromptTemplate

llm = OpenAI(temperature=0)

coref_prompt = PromptTemplate(
    template="""Identify coreferences (what pronouns refer to):

Text: {text}

List each pronoun and what it refers to:""",
    input_variables=["text"]
)

text = """
John went to the store. He bought milk and bread.
Mary called him later. She wanted to meet.
They agreed to meet at the cafe.
"""

result = llm(coref_prompt.format(text=text))
print("Coreference Resolution:")
print(result)
```

### Q54: What is event extraction?
**Answer:** Event extraction identifies events mentioned in text along with participants, time, location, and other attributes. It structures information about what happened, when, where, and to whom. Applications include news analysis, timeline construction, and threat detection in security domains.

```python
from langchain.llms import OpenAI
from langchain.prompts import PromptTemplate
from langchain.output_parsers import StructuredOutputParser, ResponseSchema

llm = OpenAI(temperature=0)

schemas = [
    ResponseSchema(name="event_type", description="Type of event"),
    ResponseSchema(name="participants", description="Who involved"),
    ResponseSchema(name="location", description="Where it happened"),
    ResponseSchema(name="time", description="When it occurred")
]

parser = StructuredOutputParser.from_response_schemas(schemas)
prompt = PromptTemplate(
    template="Extract event information:\n{format_instructions}\n\nText: {text}",
    input_variables=["text"],
    partial_variables={"format_instructions": parser.get_format_instructions()}
)

text = "Apple announced new products at their headquarters in Cupertino yesterday"
result = llm(prompt.format(text=text))
print(result)
```

### Q55: What is slot filling in NLP?
**Answer:** Slot filling extracts specific pieces of information (slots) needed to complete a task or form, common in dialogue systems and form processing. For example, booking a flight requires slots like departure city, destination, date, and time. It maps natural language to structured representations.

```python
from langchain.llms import OpenAI
from langchain.prompts import PromptTemplate

llm = OpenAI(temperature=0)

slot_prompt = PromptTemplate(
    template="""Extract slot values from user query:

Slots to fill:
- departure_city
- destination_city
- date
- num_passengers

Query: {query}

Filled slots (JSON format):""",
    input_variables=["query"]
)

queries = [
    "I want to fly from New York to London on May 15th for 2 people",
    "Book a flight to Paris next Monday",
    "3 tickets to Tokyo departing from San Francisco"
]

for query in queries:
    result = llm(slot_prompt.format(query=query))
    print(f"Query: {query}")
    print(f"Slots: {result}\n")
```

### Q56: What is knowledge graph construction from text?
**Answer:** Knowledge graph construction extracts entities and relationships from text to build structured knowledge representations as graphs. Nodes represent entities, edges represent relationships, creating a queryable knowledge base. Combines NER, relation extraction, and entity linking to transform unstructured text into structured knowledge.

```python
from langchain.llms import OpenAI
from langchain.prompts import PromptTemplate

llm = OpenAI(temperature=0)

kg_prompt = PromptTemplate(
    template="""Create knowledge graph triples from text:

Text: {text}

Format: (subject, predicate, object)
Triples:""",
    input_variables=["text"]
)

text = """
Microsoft was founded by Bill Gates and Paul Allen in 1975.
The company is headquartered in Redmond, Washington.
Satya Nadella is the current CEO of Microsoft.
"""

result = llm(kg_prompt.format(text=text))
print("Knowledge Graph Triples:")
print(result)

# Can be used to build actual graph database
print("\nThese triples can be stored in Neo4j, RDF stores, etc.")
```

### Q57: What is entity linking/disambiguation?
**Answer:** Entity linking connects entity mentions in text to entries in a knowledge base (e.g., Wikipedia), disambiguating between entities with same names. It resolves "Apple" to Apple Inc. vs. the fruit based on context. Critical for grounding text understanding in real-world knowledge.

```python
from langchain.llms import OpenAI
from langchain.prompts import PromptTemplate

llm = OpenAI(temperature=0)

linking_prompt = PromptTemplate(
    template="""Disambiguate and link entities to their meaning:

Text: {text}

For each entity, specify what it refers to:""",
    input_variables=["text"]
)

texts = [
    "Apple released new products yesterday",
    "I ate an apple for breakfast",
    "Jordan scored 30 points",  # Michael Jordan or the country?
    "Paris fashion week starts next month"
]

for text in texts:
    result = llm(linking_prompt.format(text=text))
    print(f"Text: {text}")
    print(f"Linking: {result.strip()}\n")
```

### Q58: What is temporal information extraction?
**Answer:** Temporal information extraction identifies time expressions and events, normalizing them to standard formats (timestamps, durations). It resolves relative references ("yesterday", "next week") to absolute dates and orders events temporally. Essential for timeline construction and temporal reasoning.

```python
from langchain.llms import OpenAI
from langchain.prompts import PromptTemplate
from datetime import datetime

llm = OpenAI(temperature=0)

temporal_prompt = PromptTemplate(
    template="""Extract and normalize temporal expressions:

Today's date: {today}
Text: {text}

List each temporal expression and its normalized form (YYYY-MM-DD):""",
    input_variables=["text", "today"]
)

today = datetime.now().strftime("%Y-%m-%d")
texts = [
    "The meeting is scheduled for next Monday",
    "We launched the product two weeks ago",
    "The deadline is in 3 days"
]

for text in texts:
    result = llm(temporal_prompt.format(text=text, today=today))
    print(f"Text: {text}")
    print(f"Temporal: {result.strip()}\n")
```

### Q59: What is open information extraction?
**Answer:** Open information extraction (Open IE) extracts relations without predefined schemas, discovering arbitrary relations in text automatically. Unlike traditional IE that targets specific relations, Open IE finds all relational tuples, making it scalable to web-scale text. Useful for exploring unknown domains.

```python
from langchain.llms import OpenAI
from langchain.prompts import PromptTemplate

llm = OpenAI(temperature=0)

openie_prompt = PromptTemplate(
    template="""Extract ALL relations from text (open information extraction):

Text: {text}

Format: (subject, relation, object)
Extract all meaningful relations:""",
    input_variables=["text"]
)

text = """
The smartphone features a powerful processor and excellent camera.
It supports 5G connectivity and has long battery life.
The device costs $999 and comes in three colors.
"""

result = llm(openie_prompt.format(text=text))
print("Open IE Extractions:")
print(result)
```

### Q60: What is attribute extraction?
**Answer:** Attribute extraction identifies properties and characteristics of entities from text (e.g., product features, person attributes, organization details). It populates entity profiles with descriptive information. Common in e-commerce (product specs), bioinformatics (protein properties), and customer analytics.

```python
from langchain.llms import OpenAI
from langchain.prompts import PromptTemplate
from langchain.output_parsers import StructuredOutputParser, ResponseSchema

llm = OpenAI(temperature=0)

schemas = [
    ResponseSchema(name="entity", description="The main entity"),
    ResponseSchema(name="attributes", description="Dict of attribute-value pairs")
]

parser = StructuredOutputParser.from_response_schemas(schemas)
prompt = PromptTemplate(
    template="Extract entity attributes:\n{format_instructions}\n\nText: {text}",
    input_variables=["text"],
    partial_variables={"format_instructions": parser.get_format_instructions()}
)

text = "iPhone 15 Pro has 256GB storage, A17 chip, titanium body, and 6.1 inch display"
result = llm(prompt.format(text=text))
print("Attribute Extraction:")
print(result)
```

## Text Similarity and Matching

### Q61: What is cosine similarity?
**Answer:** Cosine similarity measures the cosine of the angle between two vectors, ranging from -1 to 1 (or 0 to 1 for positive vectors). It captures orientation rather than magnitude, making it ideal for comparing text embeddings. Higher values indicate greater similarity, widely used in information retrieval and recommendation.

```python
import numpy as np
from sklearn.metrics.pairwise import cosine_similarity
from langchain.embeddings import OpenAIEmbeddings

embeddings = OpenAIEmbeddings()

# Get embeddings
texts = [
    "Machine learning is a subset of AI",
    "Artificial intelligence includes machine learning",
    "The weather is sunny today"
]

vectors = [embeddings.embed_query(text) for text in texts]

# Compute pairwise similarities
for i in range(len(texts)):
    for j in range(i+1, len(texts)):
        sim = cosine_similarity(
            [vectors[i]], [vectors[j]]
        )[0][0]
        print(f"Similarity({i}, {j}): {sim:.3f}")
        print(f"  '{texts[i][:30]}...'")
        print(f"  '{texts[j][:30]}...'\n")
```

### Q62: What is semantic similarity vs lexical similarity?
**Answer:** Lexical similarity compares surface-level word overlap without understanding meaning (e.g., Jaccard, edit distance). Semantic similarity measures meaning similarity using embeddings or knowledge bases, capturing synonyms and paraphrases. "Car" and "automobile" have low lexical but high semantic similarity.

```python
from langchain.embeddings import OpenAIEmbeddings
from sklearn.metrics.pairwise import cosine_similarity

embeddings = OpenAIEmbeddings()

# Compare two similar meaning, different words
text1 = "The vehicle was expensive"
text2 = "The car cost a lot"

# Lexical similarity (simple word overlap)
words1 = set(text1.lower().split())
words2 = set(text2.lower().split())
lexical_sim = len(words1 & words2) / len(words1 | words2)

# Semantic similarity (embeddings)
vec1 = embeddings.embed_query(text1)
vec2 = embeddings.embed_query(text2)
semantic_sim = cosine_similarity([vec1], [vec2])[0][0]

print(f"Text 1: {text1}")
print(f"Text 2: {text2}\n")
print(f"Lexical similarity: {lexical_sim:.3f}")
print(f"Semantic similarity: {semantic_sim:.3f}")
```

### Q63: What is Jaccard similarity?
**Answer:** Jaccard similarity measures overlap between two sets as the ratio of intersection to union. For text, it compares word or character sets, ranging from 0 (no overlap) to 1 (identical). Simple but effective for comparing documents, though it ignores word order and frequency.

```python
def jaccard_similarity(text1, text2):
    """Calculate Jaccard similarity between two texts"""
    words1 = set(text1.lower().split())
    words2 = set(text2.lower().split())

    intersection = words1 & words2
    union = words1 | words2

    return len(intersection) / len(union) if union else 0

# Examples
pairs = [
    ("the cat sat on the mat", "the cat sat on the floor"),
    ("machine learning is great", "deep learning is amazing"),
    ("hello world", "goodbye world")
]

for text1, text2 in pairs:
    sim = jaccard_similarity(text1, text2)
    print(f"Text 1: {text1}")
    print(f"Text 2: {text2}")
    print(f"Jaccard: {sim:.3f}\n")
```

### Q64: What is edit distance (Levenshtein distance)?
**Answer:** Edit distance counts minimum single-character edits (insertions, deletions, substitutions) needed to transform one string into another. Lower distance indicates greater similarity. Used for spell checking, fuzzy matching, and DNA sequence alignment. Normalized version divides by maximum string length.

```python
from Levenshtein import distance, ratio

def normalized_edit_distance(str1, str2):
    """Calculate normalized edit distance"""
    dist = distance(str1, str2)
    max_len = max(len(str1), len(str2))
    return dist / max_len if max_len > 0 else 0

# Examples
pairs = [
    ("kitten", "sitting"),
    ("machine", "machne"),  # typo
    ("python", "pythonic")
]

for str1, str2 in pairs:
    dist = distance(str1, str2)
    norm_dist = normalized_edit_distance(str1, str2)
    similarity = ratio(str1, str2)  # 1 - normalized distance

    print(f"'{str1}' vs '{str2}':")
    print(f"  Edit distance: {dist}")
    print(f"  Normalized: {norm_dist:.3f}")
    print(f"  Similarity: {similarity:.3f}\n")
```

### Q65: What is BM25?
**Answer:** BM25 is a ranking function that scores documents based on query term frequency and inverse document frequency, improving on TF-IDF. It uses saturation functions to prevent term frequency from dominating and considers document length normalization. Widely used in search engines for keyword-based retrieval.

```python
from rank_bm25 import BM25Okapi

# Document collection
documents = [
    "Machine learning is a subset of artificial intelligence",
    "Deep learning uses neural networks for learning",
    "Natural language processing is part of AI",
    "Python is great for machine learning"
]

# Tokenize
tokenized_docs = [doc.lower().split() for doc in documents]

# Create BM25 index
bm25 = BM25Okapi(tokenized_docs)

# Query
query = "machine learning"
tokenized_query = query.lower().split()

# Get scores
scores = bm25.get_scores(tokenized_query)

# Rank documents
ranked = sorted(enumerate(scores), key=lambda x: x[1], reverse=True)

print(f"Query: {query}\n")
for idx, score in ranked:
    print(f"Score: {score:.3f} - {documents[idx]}")
```

### Q66: What is fuzzy matching?
**Answer:** Fuzzy matching finds approximate matches between strings, tolerating errors and variations. It uses techniques like edit distance, phonetic matching, and token-based comparison. Essential for deduplication, entity matching, and handling user input errors. Libraries like FuzzyWuzzy provide easy implementation.

```python
from fuzzywuzzy import fuzz, process

# Product names with variations
products = [
    "iPhone 15 Pro Max 256GB",
    "iPhone 15 Pro Max - 256GB",
    "Apple iPhone 15 Pro Max (256GB)",
    "Samsung Galaxy S23 Ultra"
]

# User query with typos/variations
query = "iphone 15 pro max 256gb"

# Find best matches
matches = process.extract(query, products, limit=3)

print(f"Query: {query}\n")
print("Best matches:")
for match, score in matches:
    print(f"  Score {score}: {match}")

# Different similarity metrics
print(f"\nSimilarity metrics for '{query}':")
for product in products[:2]:
    print(f"\n  vs '{product}':")
    print(f"    Simple: {fuzz.ratio(query, product)}")
    print(f"    Partial: {fuzz.partial_ratio(query, product)}")
    print(f"    Token sort: {fuzz.token_sort_ratio(query, product)}")
```

### Q67: What is document similarity and how is it computed?
**Answer:** Document similarity quantifies how alike two documents are in content or meaning. Methods include vector space models (TF-IDF + cosine), semantic embeddings, or topic models. Used in plagiarism detection, duplicate detection, and recommendation systems. Choice of method depends on whether you need lexical or semantic similarity.

```python
from langchain.embeddings import OpenAIEmbeddings
from sklearn.metrics.pairwise import cosine_similarity
from sklearn.feature_extraction.text import TfidfVectorizer

embeddings = OpenAIEmbeddings()

docs = [
    "Machine learning algorithms learn from data",
    "AI systems can learn patterns from datasets",
    "The weather forecast predicts rain tomorrow"
]

# Method 1: Semantic embeddings
doc_embeddings = [embeddings.embed_query(doc) for doc in docs]
semantic_sim = cosine_similarity(doc_embeddings)

# Method 2: TF-IDF
vectorizer = TfidfVectorizer()
tfidf_matrix = vectorizer.fit_transform(docs)
tfidf_sim = cosine_similarity(tfidf_matrix)

print("Semantic Similarity Matrix:")
print(semantic_sim)
print("\nTF-IDF Similarity Matrix:")
print(tfidf_sim.toarray())
```

### Q68: What is locality-sensitive hashing (LSH)?
**Answer:** LSH hashes similar items into the same buckets with high probability, enabling efficient approximate nearest neighbor search in high-dimensional spaces. It trades exactness for speed, crucial for large-scale similarity search. Used in duplicate detection, recommendation, and image/document retrieval.

```python
from datasketch import MinHash, MinHashLSH

# Create MinHash LSH index
lsh = MinHashLSH(threshold=0.5, num_perm=128)

# Documents
docs = {
    "doc1": "Machine learning is great for data analysis",
    "doc2": "Machine learning excels at data analysis tasks",
    "doc3": "The weather is sunny today"
}

# Create MinHash for each document
minhashes = {}
for doc_id, text in docs.items():
    m = MinHash(num_perm=128)
    for word in text.lower().split():
        m.update(word.encode('utf8'))
    minhashes[doc_id] = m
    lsh.insert(doc_id, m)

# Query
query = "machine learning for analyzing data"
query_mh = MinHash(num_perm=128)
for word in query.lower().split():
    query_mh.update(word.encode('utf8'))

# Find similar documents
result = lsh.query(query_mh)
print(f"Query: {query}")
print(f"Similar docs: {result}")
```

### Q69: What is paraphrase detection?
**Answer:** Paraphrase detection identifies whether two texts express the same meaning using different words or structure. It's crucial for duplicate question detection, plagiarism identification, and text simplification evaluation. Modern approaches use semantic embeddings and fine-tuned transformers.

```python
from langchain.embeddings import OpenAIEmbeddings
from sklearn.metrics.pairwise import cosine_similarity

embeddings = OpenAIEmbeddings()

# Test pairs (paraphrase or not)
pairs = [
    ("The cat is on the mat", "A feline sits on the rug", True),
    ("I love programming", "I enjoy coding", True),
    ("The sky is blue", "Grass is green", False),
    ("AI is transformative", "Artificial intelligence changes everything", True)
]

print("Paraphrase Detection:\n")
for text1, text2, is_paraphrase in pairs:
    vec1 = embeddings.embed_query(text1)
    vec2 = embeddings.embed_query(text2)
    similarity = cosine_similarity([vec1], [vec2])[0][0]

    prediction = "Paraphrase" if similarity > 0.85 else "Not paraphrase"
    correct = "✓" if (prediction == "Paraphrase") == is_paraphrase else "✗"

    print(f"{correct} Similarity: {similarity:.3f}")
    print(f"  Text 1: {text1}")
    print(f"  Text 2: {text2}")
    print(f"  Prediction: {prediction}\n")
```

### Q70: What is cross-lingual similarity?
**Answer:** Cross-lingual similarity measures semantic similarity between texts in different languages. Multilingual embeddings or machine translation enable comparison across languages. Used in cross-lingual information retrieval, multilingual duplicate detection, and parallel corpus mining.

```python
from langchain.embeddings import OpenAIEmbeddings
from sklearn.metrics.pairwise import cosine_similarity

embeddings = OpenAIEmbeddings()

# Multilingual text pairs
pairs = [
    ("I love machine learning", "J'adore l'apprentissage automatique"),  # FR
    ("Hello world", "Hola mundo"),  # ES
    ("Artificial intelligence", "Künstliche Intelligenz")  # DE
]

print("Cross-lingual Similarity:\n")
for text1, text2 in pairs:
    vec1 = embeddings.embed_query(text1)
    vec2 = embeddings.embed_query(text2)
    similarity = cosine_similarity([vec1], [vec2])[0][0]

    print(f"Similarity: {similarity:.3f}")
    print(f"  EN: {text1}")
    print(f"  Translation: {text2}\n")
```

## Text Generation

### Q71: What is text generation?
**Answer:** Text generation creates coherent natural language text automatically using language models. Applications include chatbots, content creation, code generation, and creative writing. Modern approaches use autoregressive transformers (GPT) that predict tokens sequentially, conditioned on context and prompts.

```python
from langchain.llms import OpenAI
from langchain.prompts import PromptTemplate
from langchain.chains import LLMChain

llm = OpenAI(temperature=0.7, max_tokens=100)

prompt = PromptTemplate(
    template="Generate a {style} paragraph about {topic}:",
    input_variables=["style", "topic"]
)

chain = LLMChain(llm=llm, prompt=prompt)

# Generate different styles
topics = [
    {"style": "technical", "topic": "neural networks"},
    {"style": "creative", "topic": "future of AI"}
]

for params in topics:
    result = chain.run(**params)
    print(f"\n{params['style'].title()} about {params['topic']}:")
    print(result)
```

### Q72: What is controlled text generation?
**Answer:** Controlled text generation guides output to meet specific constraints like sentiment, topic, style, or format. Techniques include prompt engineering, fine-tuning with control codes, and constrained decoding. Essential for applications requiring specific output characteristics like positive product reviews or formal business writing.

```python
from langchain.llms import OpenAI
from langchain.prompts import PromptTemplate

llm = OpenAI(temperature=0.7)

# Control via structured prompts
controlled_prompt = PromptTemplate(
    template="""Generate a product review with these constraints:
- Sentiment: {sentiment}
- Length: {length} words
- Tone: {tone}
- Product: {product}

Review:""",
    input_variables=["sentiment", "length", "tone", "product"]
)

chain = controlled_prompt | llm

# Different controls
controls = [
    {"sentiment": "positive", "length": "50", "tone": "professional", "product": "laptop"},
    {"sentiment": "negative", "length": "30", "tone": "casual", "product": "smartphone"}
]

for ctrl in controls:
    result = chain.invoke(ctrl)
    print(f"\nControls: {ctrl}")
    print(f"Generated: {result}")
```

### Q73: What is abstractive vs extractive summarization?
**Answer:** Extractive summarization selects and combines important sentences from the source text verbatim, preserving original wording. Abstractive summarization generates new sentences that capture the essence, potentially using different words. Abstractive is more human-like but harder; extractive is simpler and more faithful.

```python
from langchain.llms import OpenAI
from langchain.prompts import PromptTemplate
from langchain.chains import LLMChain

llm = OpenAI(temperature=0)

text = """
Machine learning is a subset of artificial intelligence that focuses on
algorithms that can learn from data. Deep learning, a subset of machine
learning, uses neural networks with multiple layers. These technologies
are transforming industries from healthcare to finance.
"""

# Extractive-style prompt
extractive_prompt = PromptTemplate(
    template="Select the 2 most important sentences: {text}",
    input_variables=["text"]
)

# Abstractive prompt
abstractive_prompt = PromptTemplate(
    template="Summarize in one new sentence: {text}",
    input_variables=["text"]
)

extractive = LLMChain(llm=llm, prompt=extractive_prompt)
abstractive = LLMChain(llm=llm, prompt=abstractive_prompt)

print("Extractive:", extractive.run(text))
print("\nAbstractive:", abstractive.run(text))
```

### Q74: What is data augmentation in NLP?
**Answer:** Data augmentation artificially expands training data by creating variations of existing examples through techniques like back-translation, synonym replacement, paraphrasing, or random insertion/deletion. It improves model robustness and performance, especially with limited labeled data.

```python
import random
import nltk
from nltk.corpus import wordnet

nltk.download('wordnet', quiet=True)

def synonym_replacement(text, n=2):
    """Replace n words with synonyms"""
    words = text.split()
    new_words = words.copy()
    random_word_list = list(set([word for word in words if word.isalnum()]))
    random.shuffle(random_word_list)

    num_replaced = 0
    for random_word in random_word_list:
        synonyms = []
        for syn in wordnet.synsets(random_word):
            for lemma in syn.lemmas():
                synonyms.append(lemma.name())
        if len(synonyms) > 0:
            synonym = random.choice(list(set(synonyms)))
            new_words = [synonym if word == random_word else word for word in new_words]
            num_replaced += 1
        if num_replaced >= n:
            break

    return ' '.join(new_words)

# Original
original = "The quick brown fox jumps over the lazy dog"
print(f"Original: {original}")
print(f"Augmented 1: {synonym_replacement(original)}")
print(f"Augmented 2: {synonym_replacement(original)}")
```

### Q75: What is neural machine translation?
**Answer:** Neural machine translation (NMT) uses neural networks, typically encoder-decoder transformers, to translate text between languages. NMT learns end-to-end mappings without explicit linguistic rules, achieving state-of-the-art results. Modern systems use attention mechanisms and massive parallel corpora for training.

```python
from langchain.llms import OpenAI
from langchain.prompts import PromptTemplate
from langchain.chains import LLMChain

llm = OpenAI(temperature=0)

translation_prompt = PromptTemplate(
    template="""Translate from {source_lang} to {target_lang}:

Source text: {text}

Translation:""",
    input_variables=["source_lang", "target_lang", "text"]
)

chain = LLMChain(llm=llm, prompt=translation_prompt)

# Multiple language pairs
translations = [
    {"source_lang": "English", "target_lang": "French",
     "text": "Machine learning is transforming the world"},
    {"source_lang": "English", "target_lang": "Spanish",
     "text": "I love natural language processing"}
]

for trans in translations:
    result = chain.run(**trans)
    print(f"{trans['source_lang']} → {trans['target_lang']}:")
    print(f"  {trans['text']}")
    print(f"  {result}\n")
```

### Q76: What is dialogue generation and conversation modeling?
**Answer:** Dialogue generation creates conversational responses in multi-turn interactions, maintaining context and coherence. Conversation modeling tracks dialogue state, user intent, and history to generate appropriate responses. Used in chatbots, virtual assistants, and customer service automation.

```python
from langchain.chat_models import ChatOpenAI
from langchain.memory import ConversationBufferMemory
from langchain.chains import ConversationChain

# Initialize chat model with memory
llm = ChatOpenAI(temperature=0.7)
memory = ConversationBufferMemory()

conversation = ConversationChain(
    llm=llm,
    memory=memory,
    verbose=False
)

# Multi-turn dialogue
turns = [
    "Hi, I'm interested in learning about machine learning",
    "What prerequisites do I need?",
    "How long does it typically take to learn?"
]

print("Dialogue:")
for user_input in turns:
    response = conversation.predict(input=user_input)
    print(f"User: {user_input}")
    print(f"AI: {response}\n")
```

### Q77: What is story generation?
**Answer:** Story generation creates coherent narratives with plot, characters, and events using language models. It requires maintaining long-range consistency, character development, and narrative structure. Advanced systems use planning, knowledge graphs, and fine-tuning on story datasets.

```python
from langchain.llms import OpenAI
from langchain.prompts import PromptTemplate

llm = OpenAI(temperature=0.8, max_tokens=200)

story_prompt = PromptTemplate(
    template="""Write a short story with these elements:
- Setting: {setting}
- Main character: {character}
- Conflict: {conflict}
- Tone: {tone}

Story:""",
    input_variables=["setting", "character", "conflict", "tone"]
)

chain = story_prompt | llm

story_params = {
    "setting": "futuristic city with AI",
    "character": "a programmer",
    "conflict": "AI becomes self-aware",
    "tone": "suspenseful"
}

result = chain.invoke(story_params)
print("Generated Story:")
print(result)
```

### Q78: What is code generation from natural language?
**Answer:** Code generation converts natural language descriptions into executable code, helping developers write programs faster. Models like Codex learn from code repositories to understand programming patterns and language syntax. Used in code completion, documentation-to-code, and automated programming tools.

```python
from langchain.llms import OpenAI
from langchain.prompts import PromptTemplate

llm = OpenAI(temperature=0, model_name="gpt-3.5-turbo-instruct")

code_prompt = PromptTemplate(
    template="""Generate {language} code for this task:

Task: {task}

Code:""",
    input_variables=["language", "task"]
)

chain = code_prompt | llm

# Generate code examples
tasks = [
    {"language": "Python", "task": "function to calculate fibonacci numbers"},
    {"language": "Python", "task": "function to check if string is palindrome"}
]

for task in tasks:
    result = chain.invoke(task)
    print(f"\nTask: {task['task']}")
    print(f"Generated {task['language']} code:")
    print(result)
```

### Q79: What is question generation?
**Answer:** Question generation automatically creates questions from text, useful for education, training data creation, and testing comprehension. It requires understanding text content and formulating appropriate questions. Modern approaches use sequence-to-sequence models trained on question-answer pairs.

```python
from langchain.llms import OpenAI
from langchain.prompts import PromptTemplate

llm = OpenAI(temperature=0.7)

qg_prompt = PromptTemplate(
    template="""Generate {num_questions} questions from this text:

Text: {text}

Questions:""",
    input_variables=["text", "num_questions"]
)

chain = qg_prompt | llm

text = """
Python is a high-level programming language known for its simplicity and
readability. Created by Guido van Rossum in 1991, it has become one of
the most popular languages for data science, web development, and automation.
"""

result = chain.invoke({"text": text, "num_questions": "3"})
print("Generated Questions:")
print(result)
```

### Q80: What is text style transfer?
**Answer:** Text style transfer transforms text from one style to another while preserving content (e.g., formal to casual, positive to negative sentiment). It requires disentangling content from style. Applications include sentiment modification, formality transfer, and text simplification. Challenging due to lack of parallel training data.

```python
from langchain.llms import OpenAI
from langchain.prompts import PromptTemplate

llm = OpenAI(temperature=0.7)

style_transfer_prompt = PromptTemplate(
    template="""Rewrite this text in {target_style} style while keeping the meaning:

Original: {text}

Rewritten:""",
    input_variables=["text", "target_style"]
)

chain = style_transfer_prompt | llm

original = "The experimental results were satisfactory and aligned with our hypothesis."

styles = ["casual", "enthusiastic", "simplified"]

print(f"Original: {original}\n")
for style in styles:
    result = chain.invoke({"text": original, "target_style": style})
    print(f"{style.title()} style: {result.strip()}")
```

## Question Answering

### Q81: What is question answering (QA)?
**Answer:** Question answering systems automatically answer questions posed in natural language by extracting or generating answers from text sources. Types include extractive QA (extract answer span from text), abstractive QA (generate answer), and open-domain QA (find answers from large corpora). Used in search, customer support, and education.

```python
from langchain.llms import OpenAI
from langchain.prompts import PromptTemplate
from langchain.chains import LLMChain

llm = OpenAI(temperature=0)

qa_prompt = PromptTemplate(
    template="""Answer the question based on the context:

Context: {context}

Question: {question}

Answer:""",
    input_variables=["context", "question"]
)

chain = LLMChain(llm=llm, prompt=qa_prompt)

context = """
Python was created by Guido van Rossum and first released in 1991.
It emphasizes code readability and uses significant indentation.
Python is dynamically typed and garbage-collected.
"""

questions = [
    "Who created Python?",
    "When was Python first released?",
    "What does Python emphasize?"
]

for q in questions:
    answer = chain.run(context=context, question=q)
    print(f"Q: {q}")
    print(f"A: {answer.strip()}\n")
```

### Q82: What is extractive QA vs abstractive QA?
**Answer:** Extractive QA finds answer spans directly from source text, selecting exact text sequences. Abstractive QA generates answers in new words, potentially synthesizing from multiple sources. Extractive is more faithful but limited to source wording; abstractive is flexible but may introduce errors.

```python
from langchain.llms import OpenAI
from langchain.prompts import PromptTemplate

llm = OpenAI(temperature=0)

context = """
Machine learning models learn patterns from data. Deep learning uses
neural networks with multiple layers. These models require large
amounts of training data and computational power.
"""

# Extractive QA
extractive_prompt = PromptTemplate(
    template="""Find the exact answer span from the text:

Context: {context}
Question: {question}

Extract exact phrase:""",
    input_variables=["context", "question"]
)

# Abstractive QA
abstractive_prompt = PromptTemplate(
    template="""Answer the question in your own words:

Context: {context}
Question: {question}

Generated answer:""",
    input_variables=["context", "question"]
)

question = "What do machine learning models do?"

extractive = llm(extractive_prompt.format(context=context, question=question))
abstractive = llm(abstractive_prompt.format(context=context, question=question))

print(f"Question: {question}\n")
print(f"Extractive: {extractive.strip()}")
print(f"Abstractive: {abstractive.strip()}")
```

### Q83: What is multi-hop reasoning in QA?
**Answer:** Multi-hop reasoning requires combining information from multiple text passages or reasoning steps to answer questions. Unlike single-hop QA that finds direct answers, multi-hop requires inference across scattered information. Essential for complex questions requiring synthesizing evidence from different sources.

```python
from langchain.llms import OpenAI
from langchain.prompts import PromptTemplate

llm = OpenAI(temperature=0)

multi_hop_prompt = PromptTemplate(
    template="""Answer using multi-hop reasoning:

Context 1: {context1}
Context 2: {context2}

Question: {question}

Reasoning steps:
1) From context 1:
2) From context 2:
3) Combined answer:""",
    input_variables=["context1", "context2", "question"]
)

context1 = "John works at TechCorp. TechCorp is located in San Francisco."
context2 = "San Francisco is in California. California is on the west coast."

question = "Which coast is John's workplace on?"

result = llm(multi_hop_prompt.format(
    context1=context1,
    context2=context2,
    question=question
))

print(f"Question: {question}\n")
print(f"Multi-hop reasoning:\n{result}")
```

### Q84: What is conversational QA?
**Answer:** Conversational QA handles multi-turn question-answering dialogues where questions may reference previous context or answers. It requires maintaining conversation history and resolving references across turns. Used in interactive help systems and virtual assistants.

```python
from langchain.chat_models import ChatOpenAI
from langchain.memory import ConversationBufferMemory
from langchain.chains import ConversationChain

llm = ChatOpenAI(temperature=0)
memory = ConversationBufferMemory()

conversation = ConversationChain(
    llm=llm,
    memory=memory,
    verbose=False
)

context = """I'll help with questions about this document:
Python is a programming language created in 1991. It's used for web development,
data science, and automation."""

# Multi-turn QA
turns = [
    context,
    "Who created Python?",
    "When was it created?",
    "What is it used for?"  # "it" refers to Python from context
]

print("Conversational QA:\n")
for turn in turns:
    if turn == context:
        response = conversation.predict(input=turn)
        print(f"System: {response}\n")
    else:
        response = conversation.predict(input=turn)
        print(f"Q: {turn}")
        print(f"A: {response}\n")
```

### Q85: What is reading comprehension?
**Answer:** Reading comprehension tests understanding of text by requiring answers to questions about passages. It evaluates deep understanding including inference, reasoning, and synthesis. Benchmarks like SQuAD, RACE, and GLUE measure model reading comprehension capabilities. Foundation for many NLP applications.

```python
from langchain.llms import OpenAI
from langchain.prompts import PromptTemplate

llm = OpenAI(temperature=0)

comprehension_prompt = PromptTemplate(
    template="""Read the passage and answer the question:

Passage: {passage}

Question: {question}

Provide a detailed answer showing understanding:""",
    input_variables=["passage", "question"]
)

passage = """
The industrial revolution transformed manufacturing through mechanization
and steam power. It began in Britain in the late 18th century and spread
globally, fundamentally changing economic and social structures. While it
increased productivity and wealth, it also created new challenges including
urban overcrowding and labor exploitation.
"""

questions = [
    "Where did the industrial revolution begin?",
    "What were both positive and negative impacts?",
    "How did it change society?"
]

for q in questions:
    answer = llm(comprehension_prompt.format(passage=passage, question=q))
    print(f"Q: {q}")
    print(f"A: {answer.strip()}\n")
```

### Q86: What is open-domain QA?
**Answer:** Open-domain QA answers questions about any topic without domain restrictions, retrieving information from large knowledge sources (web, Wikipedia, databases). It combines retrieval (finding relevant documents) and reading (extracting answers). Challenges include scale, ambiguity, and ensuring factual accuracy.

```python
from langchain.embeddings import OpenAIEmbeddings
from langchain.vectorstores import FAISS
from langchain.chains import RetrievalQA
from langchain.llms import OpenAI

# Simulate knowledge base
knowledge = [
    "The Eiffel Tower is located in Paris, France and was built in 1889.",
    "Python programming language was created by Guido van Rossum.",
    "The Great Wall of China is over 13,000 miles long.",
    "Machine learning is a subset of artificial intelligence.",
    "Shakespeare wrote Romeo and Juliet in the 1590s."
]

embeddings = OpenAIEmbeddings()
vectorstore = FAISS.from_texts(knowledge, embeddings)

llm = OpenAI(temperature=0)
qa_chain = RetrievalQA.from_chain_type(
    llm=llm,
    retriever=vectorstore.as_retriever()
)

# Open-domain questions
questions = [
    "Where is the Eiffel Tower?",
    "Who created Python?",
    "What is machine learning?"
]

for q in questions:
    answer = qa_chain.run(q)
    print(f"Q: {q}")
    print(f"A: {answer}\n")
```

### Q87: What is visual question answering (VQA)?
**Answer:** Visual question answering answers questions about images, requiring joint understanding of vision and language. Models process both image features and question text to generate answers. Used in accessibility tools, image search, and multimodal assistants. Requires multimodal architectures combining CNNs and transformers.

```python
from langchain.llms import OpenAI
from langchain.prompts import PromptTemplate

# Note: Actual VQA requires vision models
# This demonstrates the concept using descriptions

llm = OpenAI(temperature=0)

vqa_prompt = PromptTemplate(
    template="""Given this image description, answer the question:

Image: {image_description}
Question: {question}

Answer:""",
    input_variables=["image_description", "question"]
)

# Simulating with image descriptions
image_desc = "A photo showing a brown dog playing with a red ball in a green park"

questions = [
    "What color is the dog?",
    "What is the dog doing?",
    "Where is this scene?"
]

print("Visual Question Answering:\n")
for q in questions:
    answer = llm(vqa_prompt.format(image_description=image_desc, question=q))
    print(f"Q: {q}")
    print(f"A: {answer.strip()}\n")
```

### Q88: What is fact verification?
**Answer:** Fact verification assesses whether claims are supported by evidence, classifying statements as true, false, or unverifiable. It retrieves relevant evidence and performs inference to determine claim validity. Critical for combating misinformation and ensuring factual accuracy in QA systems.

```python
from langchain.llms import OpenAI
from langchain.prompts import PromptTemplate

llm = OpenAI(temperature=0)

verification_prompt = PromptTemplate(
    template="""Verify this claim using the evidence:

Claim: {claim}
Evidence: {evidence}

Classification: [SUPPORTED / REFUTED / NOT ENOUGH INFO]
Explanation:""",
    input_variables=["claim", "evidence"]
)

cases = [
    {
        "claim": "Python was created in 1991",
        "evidence": "Python was first released by Guido van Rossum in 1991"
    },
    {
        "claim": "Python is the oldest programming language",
        "evidence": "Python was created in 1991. FORTRAN was created in 1957"
    }
]

for case in cases:
    result = llm(verification_prompt.format(**case))
    print(f"Claim: {case['claim']}")
    print(f"Verification: {result.strip()}\n")
```

### Q89: What is semantic search?
**Answer:** Semantic search retrieves information based on meaning and intent rather than keyword matching. It uses embeddings to find semantically similar content, understanding synonyms, paraphrases, and context. Improves search relevance over traditional keyword-based approaches.

```python
from langchain.embeddings import OpenAIEmbeddings
from langchain.vectorstores import FAISS

embeddings = OpenAIEmbeddings()

# Document collection
documents = [
    "Neural networks are computational models inspired by the brain",
    "Machine learning algorithms learn patterns from data",
    "Natural language processing enables computers to understand text",
    "Computer vision allows machines to interpret images"
]

# Create semantic search index
vectorstore = FAISS.from_texts(documents, embeddings)

# Semantic queries (not exact keyword matches)
queries = [
    "How do computers understand human language?",
    "What are brain-inspired AI models?"
]

print("Semantic Search Results:\n")
for query in queries:
    results = vectorstore.similarity_search(query, k=1)
    print(f"Query: {query}")
    print(f"Best match: {results[0].page_content}\n")
```

### Q90: What is answer ranking in QA?
**Answer:** Answer ranking scores and orders candidate answers by relevance and correctness. It considers factors like answer span confidence, passage relevance, and answer type matching. Used in QA systems to present best answers first, improving user experience and accuracy.

```python
from langchain.embeddings import OpenAIEmbeddings
from sklearn.metrics.pairwise import cosine_similarity

embeddings = OpenAIEmbeddings()

question = "What is machine learning?"

# Candidate answers
candidates = [
    "A type of food preparation",
    "Algorithms that learn from data automatically",
    "A subset of AI that enables computers to learn patterns",
    "A programming language"
]

# Rank by semantic similarity to question
question_vec = embeddings.embed_query(question)
candidate_vecs = [embeddings.embed_query(c) for c in candidates]

scores = [
    cosine_similarity([question_vec], [cv])[0][0]
    for cv in candidate_vecs
]

# Rank answers
ranked = sorted(zip(candidates, scores), key=lambda x: x[1], reverse=True)

print(f"Question: {question}\n")
print("Ranked Answers:")
for i, (answer, score) in enumerate(ranked, 1):
    print(f"{i}. [{score:.3f}] {answer}")
```

## Advanced Topics

### Q91: What is active learning in NLP?
**Answer:** Active learning selectively queries human annotators for labels on the most informative examples, minimizing annotation costs while maximizing model performance. It identifies uncertain or diverse samples for labeling. Particularly valuable when labeled data is expensive but unlabeled data is abundant.

```python
import numpy as np
from sklearn.metrics import accuracy_score

# Simulate active learning
def uncertainty_sampling(probabilities, n=5):
    """Select most uncertain examples"""
    # Calculate uncertainty (entropy or margin)
    uncertainties = 1 - np.max(probabilities, axis=1)
    # Return indices of most uncertain
    return np.argsort(uncertainties)[-n:]

# Simulated model predictions (probabilities)
predictions = np.array([
    [0.9, 0.1],  # Confident
    [0.55, 0.45],  # Uncertain
    [0.51, 0.49],  # Very uncertain
    [0.95, 0.05],  # Confident
    [0.52, 0.48],  # Uncertain
])

# Select examples for labeling
to_label = uncertainty_sampling(predictions, n=2)

print("Active Learning - Uncertainty Sampling:")
print(f"\nSample probabilities:\n{predictions}")
print(f"\nMost uncertain samples to label: {to_label}")
print(f"Their probabilities: {predictions[to_label]}")
```

### Q92: What is semi-supervised learning in NLP?
**Answer:** Semi-supervised learning leverages both labeled and unlabeled data, using small labeled datasets and large unlabeled corpora to improve performance. Techniques include self-training, co-training, and consistency regularization. Effective when labeling is expensive but unlabeled text is abundant.

```python
from langchain.llms import OpenAI
from langchain.prompts import PromptTemplate

llm = OpenAI(temperature=0)

# Demonstrate pseudo-labeling concept
pseudo_label_prompt = PromptTemplate(
    template="""Given these labeled examples:
{labeled_examples}

Predict labels for these unlabeled examples:
{unlabeled_examples}

Predictions:""",
    input_variables=["labeled_examples", "unlabeled_examples"]
)

labeled = """
"Great product!" -> Positive
"Terrible service" -> Negative
"Absolutely love it" -> Positive
"""

unlabeled = """
1. "Pretty good experience"
2. "Not what I expected"
3. "Highly recommend"
"""

result = llm(pseudo_label_prompt.format(
    labeled_examples=labeled,
    unlabeled_examples=unlabeled
))

print("Semi-Supervised Learning (Pseudo-labeling):")
print(result)
```

### Q93: What is multi-task learning in NLP?
**Answer:** Multi-task learning trains a single model on multiple related tasks simultaneously, sharing representations across tasks. Tasks benefit from shared knowledge, improving generalization and data efficiency. Common in NLP where models jointly learn tasks like NER, POS tagging, and sentiment analysis.

```python
from langchain.llms import OpenAI
from langchain.prompts import PromptTemplate

llm = OpenAI(temperature=0)

# Multi-task prompt
multi_task_prompt = PromptTemplate(
    template="""Perform multiple NLP tasks on this text:

Text: {text}

Tasks:
1. Sentiment Analysis:
2. Named Entity Recognition:
3. Topic Classification:
4. Key Phrases:""",
    input_variables=["text"]
)

text = "Apple CEO Tim Cook announced impressive quarterly results in Cupertino yesterday"

result = llm(multi_task_prompt.format(text=text))

print("Multi-Task Learning Output:")
print(result)
print("\nNote: Shared representations help all tasks improve together")
```

### Q94: What is domain adaptation in NLP?
**Answer:** Domain adaptation transfers models trained on source domains to target domains with different distributions. Techniques include fine-tuning, domain-adversarial training, and data augmentation. Essential when target domain has limited labeled data but source domain is well-resourced.

```python
from langchain.llms import OpenAI
from langchain.prompts import FewShotPromptTemplate, PromptTemplate

llm = OpenAI(temperature=0)

# Source domain examples (general)
source_examples = [
    {"text": "Great product", "label": "positive"},
    {"text": "Bad quality", "label": "negative"}
]

# Target domain (medical)
target_text = "The treatment was effective and well-tolerated"

# Adaptation through few-shot learning
example_prompt = PromptTemplate(
    input_variables=["text", "label"],
    template="Text: {text}\nSentiment: {label}"
)

few_shot = FewShotPromptTemplate(
    examples=source_examples,
    example_prompt=example_prompt,
    prefix="Adapt to medical domain sentiment:",
    suffix="Text: {input}\nSentiment:",
    input_variables=["input"]
)

result = llm(few_shot.format(input=target_text))
print(f"Domain Adaptation (general → medical):")
print(f"Target text: {target_text}")
print(f"Adapted prediction: {result}")
```

### Q95: What is catastrophic forgetting?
**Answer:** Catastrophic forgetting occurs when neural networks forget previously learned tasks when trained on new ones, overwriting old knowledge. It's a major challenge in continual learning. Solutions include experience replay, regularization methods (EWC), and multi-task learning architectures.

```python
from langchain.llms import OpenAI
from langchain.prompts import PromptTemplate

llm = OpenAI(temperature=0)

# Demonstrate the concept
concept_prompt = PromptTemplate(
    template="""Explain catastrophic forgetting with this scenario:

Scenario: {scenario}

Explanation of the problem and solution:""",
    input_variables=["scenario"]
)

scenario = """
A model is trained on English sentiment analysis and achieves 95% accuracy.
Then it's fine-tuned on French sentiment analysis.
After French training, English accuracy drops to 60%.
"""

result = llm(concept_prompt.format(scenario=scenario))

print("Catastrophic Forgetting:")
print(result)
print("\nSolutions: Experience replay, EWC, multi-task learning")
```

### Q96: What is model distillation in NLP?
**Answer:** Model distillation transfers knowledge from large "teacher" models to smaller "student" models, maintaining performance while reducing size. Students learn from teacher's soft predictions rather than hard labels. Enables deployment of capable models on resource-constrained devices.

```python
from langchain.llms import OpenAI
from langchain.prompts import PromptTemplate

llm = OpenAI(temperature=0)

# Conceptual demonstration
distillation_prompt = PromptTemplate(
    template="""Explain knowledge distillation:

Teacher model: {teacher}
Student model: {student}
How does distillation work?""",
    input_variables=["teacher", "student"]
)

result = llm(distillation_prompt.format(
    teacher="Large 175B parameter GPT model",
    student="Small 1B parameter model"
))

print("Knowledge Distillation:")
print(result)

print("\nBenefits:")
print("- Faster inference")
print("- Lower memory")
print("- Maintains ~performance")
```

### Q97: What is adversarial training in NLP?
**Answer:** Adversarial training augments data with adversarial examples (small perturbations that fool models) to improve robustness. For NLP, this includes word substitutions, typos, or paraphrases. Makes models more resilient to attacks and natural variations.

```python
import random

def generate_adversarial(text, num_changes=2):
    """Generate adversarial examples through perturbations"""
    words = text.split()

    # Character-level perturbations
    adversarial = words.copy()
    indices = random.sample(range(len(words)), min(num_changes, len(words)))

    for idx in indices:
        word = list(adversarial[idx])
        if len(word) > 2:
            # Swap adjacent characters
            pos = random.randint(0, len(word)-2)
            word[pos], word[pos+1] = word[pos+1], word[pos]
            adversarial[idx] = ''.join(word)

    return ' '.join(adversarial)

# Original text
original = "This product is excellent and amazing"

print("Adversarial Training Examples:")
print(f"Original: {original}")

for i in range(3):
    adversarial = generate_adversarial(original)
    print(f"Adversarial {i+1}: {adversarial}")

print("\nModel trained on both should be more robust")
```

### Q98: What is interpretability and explainability in NLP?
**Answer:** Interpretability reveals how models make decisions through attention weights, feature importance, or saliency maps. Explainability provides human-understandable reasons for predictions. Critical for trust, debugging, and compliance in high-stakes applications like medical diagnosis or legal decisions.

```python
from langchain.llms import OpenAI
from langchain.prompts import PromptTemplate

llm = OpenAI(temperature=0)

# Request explanation with prediction
explainable_prompt = PromptTemplate(
    template="""Classify the text and explain your reasoning:

Text: {text}

Classification:
Explanation (which words/phrases led to this decision):""",
    input_variables=["text"]
)

texts = [
    "This movie was absolutely fantastic!",
    "The service was slow but the food was decent"
]

print("Explainable NLP:\n")
for text in texts:
    result = llm(explainable_prompt.format(text=text))
    print(f"Text: {text}")
    print(f"Result:\n{result}\n")
```

### Q99: What is meta-learning in NLP?
**Answer:** Meta-learning (learning to learn) trains models to quickly adapt to new tasks with minimal examples by learning across many tasks. Models learn general learning strategies that transfer to new tasks. Particularly useful for few-shot learning and rapid task adaptation.

```python
from langchain.llms import OpenAI
from langchain.prompts import FewShotPromptTemplate, PromptTemplate

llm = OpenAI(temperature=0)

# Meta-learning: Learn the pattern of learning
def create_task_prompt(examples, task_name):
    """Create few-shot prompt for new task"""
    example_prompt = PromptTemplate(
        input_variables=["input", "output"],
        template="Input: {input}\nOutput: {output}"
    )

    return FewShotPromptTemplate(
        examples=examples,
        example_prompt=example_prompt,
        prefix=f"Learn to solve {task_name}:",
        suffix="Input: {input}\nOutput:",
        input_variables=["input"]
    )

# Task 1: Sentiment
task1_examples = [
    {"input": "Great!", "output": "positive"},
    {"input": "Bad", "output": "negative"}
]

# Task 2: Translation
task2_examples = [
    {"input": "hello", "output": "hola"},
    {"input": "bye", "output": "adiós"}
]

# Quick adaptation to new tasks
prompt1 = create_task_prompt(task1_examples, "sentiment")
prompt2 = create_task_prompt(task2_examples, "translation")

print("Meta-Learning (quick task adaptation):")
print("Task 1:", llm(prompt1.format(input="Awesome")))
print("Task 2:", llm(prompt2.format(input="friend")))
```

### Q100: What is continual/lifelong learning in NLP?
**Answer:** Continual learning enables models to learn from continuous data streams, acquiring new knowledge while retaining old information. It addresses catastrophic forgetting through techniques like memory replay, regularization, and dynamic architectures. Essential for systems that must adapt to evolving data.

```python
from langchain.llms import OpenAI
from langchain.prompts import PromptTemplate

llm = OpenAI(temperature=0)

# Simulate continual learning scenario
continual_prompt = PromptTemplate(
    template="""Describe continual learning for this scenario:

Scenario: {scenario}

How would continual learning help?
What challenges exist?""",
    input_variables=["scenario"]
)

scenario = """
A chatbot starts by learning customer support for Product A.
Later, it needs to learn about Product B without forgetting Product A.
Then Product C is added.
Over time, products evolve and new ones are introduced.
"""

result = llm(continual_prompt.format(scenario=scenario))

print("Continual/Lifelong Learning:")
print(result)

print("\nKey Techniques:")
print("- Memory replay")
print("- Elastic Weight Consolidation")
print("- Progressive neural networks")
print("- Dynamic architecture expansion")
```

---

## Summary

This document covers 100 essential NLP questions and answers tailored for Python developers working with LangChain, LangGraph, and OpenAI LLMs. Topics include:

- **Fundamentals**: Tokenization, embeddings, syntax/semantics
- **Preprocessing**: Normalization, n-grams, TF-IDF
- **Language Models**: Transformers, BERT, GPT, prompting
- **Advanced Concepts**: Attention, RAG, fine-tuning
- **Classification**: Sentiment, intent, topic modeling
- **Information Extraction**: NER, relations, events
- **Similarity**: Cosine, semantic, fuzzy matching
- **Generation**: Text, dialogue, code, summarization
- **Question Answering**: Extractive, abstractive, multi-hop
- **Advanced Topics**: Active learning, distillation, interpretability

Each answer includes practical code examples using the Python NLP stack!
