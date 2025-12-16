# PyTorch Essentials: 50 Q&A with Simple Examples

## Overview
This guide provides 50 essential questions and answers about PyTorch for deep learning and LLM development, with practical code examples you can run immediately.

---

## Section 1: PyTorch Basics (Q1-Q10)

### Q1: What is PyTorch and why use it for LLMs?
**A:** PyTorch is a deep learning framework that provides:
- Dynamic computation graphs (define-by-run)
- Intuitive Python-like syntax
- Strong GPU acceleration
- Extensive ecosystem for LLMs (Transformers, Lightning, etc.)

**Simple example**:
```python
import torch

# Create a tensor
x = torch.tensor([1, 2, 3, 4, 5])
print(x)  # tensor([1, 2, 3, 4, 5])

# Basic operations
y = x * 2
print(y)  # tensor([ 2,  4,  6,  8, 10])

# Move to GPU if available
device = torch.device('cuda' if torch.cuda.is_available() else 'cpu')
x = x.to(device)
print(f"Device: {device}")
```

### Q2: What are tensors and how do you create them?
**A:** Tensors are multi-dimensional arrays similar to NumPy arrays but with GPU support.

**Creation methods**:
```python
import torch

# From list
t1 = torch.tensor([1, 2, 3])

# Zeros
t2 = torch.zeros(3, 4)  # 3x4 matrix of zeros

# Ones
t3 = torch.ones(2, 3)  # 2x3 matrix of ones

# Random
t4 = torch.rand(2, 3)  # Uniform [0, 1)
t5 = torch.randn(2, 3)  # Normal distribution

# Range
t6 = torch.arange(0, 10, 2)  # [0, 2, 4, 6, 8]

# Like another tensor
t7 = torch.zeros_like(t4)  # Same shape as t4

# From numpy
import numpy as np
arr = np.array([1, 2, 3])
t8 = torch.from_numpy(arr)

print(f"t1: {t1}")
print(f"t2 shape: {t2.shape}")
print(f"t4:\n{t4}")
```

### Q3: How do you perform basic tensor operations?
**A:** PyTorch supports NumPy-like operations with additional features.

**Examples**:
```python
import torch

# Create tensors
a = torch.tensor([[1, 2], [3, 4]], dtype=torch.float32)
b = torch.tensor([[5, 6], [7, 8]], dtype=torch.float32)

# Element-wise operations
print("Addition:", a + b)
print("Subtraction:", a - b)
print("Multiplication:", a * b)
print("Division:", a / b)

# Matrix multiplication
print("Matmul:", torch.matmul(a, b))
# or
print("@:", a @ b)

# Transpose
print("Transpose:", a.T)

# Sum, mean, max
print("Sum:", a.sum())
print("Mean:", a.mean())
print("Max:", a.max())
print("Argmax:", a.argmax())  # Index of max value

# Reshape
c = torch.arange(12)
print("Original:", c)
print("Reshaped:", c.reshape(3, 4))
print("View:", c.view(2, 6))
```

### Q4: What's the difference between .view() and .reshape()?
**A:** Both change tensor shape but with key differences:

**Example**:
```python
import torch

x = torch.arange(12)

# .view() requires contiguous memory
y = x.view(3, 4)
print("View:", y)

# .reshape() works on non-contiguous tensors too
z = x.reshape(3, 4)
print("Reshape:", z)

# When tensor is not contiguous, view() fails
x_t = x.T  # Transpose may create non-contiguous tensor
try:
    y = x_t.view(4, 3)  # May fail
except RuntimeError as e:
    print(f"View error: {e}")

z = x_t.reshape(4, 3)  # Works
print("Reshape on non-contiguous:", z)

# Make contiguous
x_contiguous = x_t.contiguous()
y = x_contiguous.view(4, 3)  # Now works
```

**Tip**: Use `.reshape()` for safety, `.view()` for performance when you know tensor is contiguous.

### Q5: How do you move tensors between CPU and GPU?
**A:** Use `.to()`, `.cuda()`, or `.cpu()` methods.

**Example**:
```python
import torch

# Check if CUDA is available
print(f"CUDA available: {torch.cuda.is_available()}")
print(f"CUDA device count: {torch.cuda.device_count()}")

# Create tensor on CPU
x = torch.tensor([1, 2, 3, 4, 5])
print(f"Device: {x.device}")  # cpu

# Move to GPU
if torch.cuda.is_available():
    # Method 1: .cuda()
    x_gpu = x.cuda()
    print(f"GPU device: {x_gpu.device}")

    # Method 2: .to()
    device = torch.device('cuda')
    x_gpu2 = x.to(device)

    # Specify GPU number (if multiple GPUs)
    x_gpu3 = x.to('cuda:0')  # First GPU

    # Move back to CPU
    x_cpu = x_gpu.cpu()
    print(f"Back to CPU: {x_cpu.device}")
else:
    print("No GPU available, using CPU")
    device = torch.device('cpu')

# Best practice: device-agnostic code
device = torch.device('cuda' if torch.cuda.is_available() else 'cpu')
x = x.to(device)
```

### Q6: What is autograd and how does it work?
**A:** Autograd is PyTorch's automatic differentiation engine for computing gradients.

**Example**:
```python
import torch

# Create tensor with gradient tracking
x = torch.tensor(3.0, requires_grad=True)
print(f"x: {x}")

# Define computation
y = x ** 2 + 2 * x + 1
print(f"y: {y}")

# Compute gradients
y.backward()  # dy/dx = 2x + 2

# Access gradient
print(f"dy/dx at x=3: {x.grad}")  # Should be 2*3 + 2 = 8

# Multiple variables
a = torch.tensor(2.0, requires_grad=True)
b = torch.tensor(3.0, requires_grad=True)

z = a * b + a ** 2
z.backward()

print(f"dz/da: {a.grad}")  # b + 2a = 3 + 4 = 7
print(f"dz/db: {b.grad}")  # a = 2

# Disable gradient tracking (for inference)
with torch.no_grad():
    w = x ** 2
    print(f"w requires_grad: {w.requires_grad}")  # False
```

### Q7: How do you create a simple neural network?
**A:** Use `torch.nn.Module` as the base class.

**Example**:
```python
import torch
import torch.nn as nn

# Define network
class SimpleNet(nn.Module):
    def __init__(self, input_size, hidden_size, output_size):
        super(SimpleNet, self).__init__()
        self.fc1 = nn.Linear(input_size, hidden_size)
        self.relu = nn.ReLU()
        self.fc2 = nn.Linear(hidden_size, output_size)

    def forward(self, x):
        x = self.fc1(x)
        x = self.relu(x)
        x = self.fc2(x)
        return x

# Create model
model = SimpleNet(input_size=10, hidden_size=20, output_size=2)
print(model)

# Forward pass
x = torch.randn(5, 10)  # Batch of 5 samples
output = model(x)
print(f"Output shape: {output.shape}")  # [5, 2]

# Count parameters
total_params = sum(p.numel() for p in model.parameters())
print(f"Total parameters: {total_params}")

# Print each layer's parameters
for name, param in model.named_parameters():
    print(f"{name}: {param.shape}")
```

### Q8: What are common activation functions and when to use them?
**A:** Activation functions add non-linearity to networks.

**Example**:
```python
import torch
import torch.nn as nn

x = torch.linspace(-3, 3, 100)

# ReLU - most common for hidden layers
relu = nn.ReLU()
y_relu = relu(x)

# Leaky ReLU - prevents dying neurons
leaky_relu = nn.LeakyReLU(negative_slope=0.1)
y_leaky = leaky_relu(x)

# Sigmoid - for binary classification output
sigmoid = nn.Sigmoid()
y_sigmoid = sigmoid(x)

# Tanh - normalized to [-1, 1]
tanh = nn.Tanh()
y_tanh = tanh(x)

# Softmax - for multi-class classification output
softmax = nn.Softmax(dim=0)
logits = torch.tensor([2.0, 1.0, 0.1])
y_softmax = softmax(logits)
print(f"Softmax output: {y_softmax}")
print(f"Sum: {y_softmax.sum()}")  # Should be 1.0

# GELU - used in transformers
gelu = nn.GELU()
y_gelu = gelu(x)

# Practical example
class Network(nn.Module):
    def __init__(self):
        super().__init__()
        self.fc1 = nn.Linear(10, 20)
        self.fc2 = nn.Linear(20, 2)

    def forward(self, x):
        x = torch.relu(self.fc1(x))  # ReLU for hidden layer
        x = self.fc2(x)  # No activation, will apply softmax in loss
        return x
```

**When to use**:
- **ReLU**: Default for hidden layers (simple, fast)
- **Leaky ReLU/ELU**: When facing dying ReLU problem
- **GELU**: Transformers and language models
- **Sigmoid**: Binary classification output
- **Softmax**: Multi-class classification output
- **Tanh**: When outputs need to be in [-1, 1]

### Q9: How do you implement a training loop?
**A:** Basic training loop includes forward pass, loss computation, backprop, and optimization.

**Example**:
```python
import torch
import torch.nn as nn
import torch.optim as optim

# 1. Define model
class SimpleModel(nn.Module):
    def __init__(self):
        super().__init__()
        self.fc1 = nn.Linear(10, 20)
        self.fc2 = nn.Linear(20, 1)

    def forward(self, x):
        x = torch.relu(self.fc1(x))
        x = self.fc2(x)
        return x

# 2. Setup
model = SimpleModel()
criterion = nn.MSELoss()
optimizer = optim.Adam(model.parameters(), lr=0.001)

# 3. Dummy data
X_train = torch.randn(100, 10)
y_train = torch.randn(100, 1)

# 4. Training loop
num_epochs = 10
batch_size = 10

for epoch in range(num_epochs):
    total_loss = 0

    # Mini-batch training
    for i in range(0, len(X_train), batch_size):
        # Get batch
        batch_X = X_train[i:i+batch_size]
        batch_y = y_train[i:i+batch_size]

        # Forward pass
        outputs = model(batch_X)
        loss = criterion(outputs, batch_y)

        # Backward pass
        optimizer.zero_grad()  # Clear gradients
        loss.backward()        # Compute gradients
        optimizer.step()       # Update weights

        total_loss += loss.item()

    # Print progress
    avg_loss = total_loss / (len(X_train) // batch_size)
    print(f"Epoch [{epoch+1}/{num_epochs}], Loss: {avg_loss:.4f}")

print("Training complete!")
```

### Q10: What are DataLoader and Dataset?
**A:** `Dataset` stores data, `DataLoader` handles batching, shuffling, and parallel loading.

**Example**:
```python
import torch
from torch.utils.data import Dataset, DataLoader
import numpy as np

# 1. Custom Dataset
class CustomDataset(Dataset):
    def __init__(self, data, labels):
        self.data = data
        self.labels = labels

    def __len__(self):
        return len(self.data)

    def __getitem__(self, idx):
        return self.data[idx], self.labels[idx]

# 2. Create data
X = torch.randn(100, 10)
y = torch.randint(0, 2, (100,))

dataset = CustomDataset(X, y)
print(f"Dataset size: {len(dataset)}")

# 3. Create DataLoader
dataloader = DataLoader(
    dataset,
    batch_size=10,
    shuffle=True,      # Shuffle data each epoch
    num_workers=0,     # Parallel loading (0 for main process)
    drop_last=False    # Keep last incomplete batch
)

# 4. Iterate through batches
for batch_idx, (data, labels) in enumerate(dataloader):
    print(f"Batch {batch_idx}: data shape = {data.shape}, labels shape = {labels.shape}")
    if batch_idx == 2:  # Show first 3 batches
        break

# 5. Using built-in datasets (for images)
from torchvision import datasets, transforms

# Example: MNIST (commented out - requires download)
# transform = transforms.ToTensor()
# mnist_train = datasets.MNIST(root='./data', train=True, download=True, transform=transform)
# mnist_loader = DataLoader(mnist_train, batch_size=32, shuffle=True)
```

---

## Section 2: Neural Network Components (Q11-Q20)

### Q11: What are common loss functions and when to use them?
**A:** Loss functions measure prediction error.

**Example**:
```python
import torch
import torch.nn as nn

# Sample predictions and targets
predictions = torch.tensor([[0.8, 0.2], [0.3, 0.7], [0.9, 0.1]])
targets = torch.tensor([0, 1, 0])  # Class indices

# 1. CrossEntropyLoss - for multi-class classification
ce_loss = nn.CrossEntropyLoss()
loss1 = ce_loss(predictions, targets)
print(f"CrossEntropy Loss: {loss1.item():.4f}")

# 2. BCELoss - for binary classification (requires sigmoid)
sigmoid_pred = torch.sigmoid(torch.tensor([0.5, 2.0, -1.0]))
binary_target = torch.tensor([0.0, 1.0, 0.0])
bce_loss = nn.BCELoss()
loss2 = bce_loss(sigmoid_pred, binary_target)
print(f"BCE Loss: {loss2.item():.4f}")

# 3. MSELoss - for regression
mse_loss = nn.MSELoss()
pred_regression = torch.tensor([2.5, 3.7, 1.2])
target_regression = torch.tensor([2.0, 4.0, 1.5])
loss3 = mse_loss(pred_regression, target_regression)
print(f"MSE Loss: {loss3.item():.4f}")

# 4. L1Loss - for regression (less sensitive to outliers)
l1_loss = nn.L1Loss()
loss4 = l1_loss(pred_regression, target_regression)
print(f"L1 Loss: {loss4.item():.4f}")

# 5. NLLLoss - with log_softmax (used in language models)
log_probs = torch.log_softmax(predictions, dim=1)
nll_loss = nn.NLLLoss()
loss5 = nll_loss(log_probs, targets)
print(f"NLL Loss: {loss5.item():.4f}")
```

**Use cases**:
- **CrossEntropyLoss**: Multi-class classification (combines softmax + NLL)
- **BCELoss**: Binary classification
- **MSELoss**: Regression, autoencoder reconstruction
- **L1Loss**: Regression with outliers
- **NLLLoss**: When using log_softmax manually

### Q12: What are optimizers and which one to choose?
**A:** Optimizers update model parameters based on gradients.

**Example**:
```python
import torch
import torch.nn as nn
import torch.optim as optim

model = nn.Linear(10, 2)

# 1. SGD - Simple but effective
optimizer_sgd = optim.SGD(model.parameters(), lr=0.01, momentum=0.9)

# 2. Adam - Most popular (adaptive learning rate)
optimizer_adam = optim.Adam(model.parameters(), lr=0.001, betas=(0.9, 0.999))

# 3. AdamW - Adam with weight decay (better for transformers)
optimizer_adamw = optim.AdamW(model.parameters(), lr=0.001, weight_decay=0.01)

# 4. RMSprop - Good for RNNs
optimizer_rmsprop = optim.RMSprop(model.parameters(), lr=0.001)

# 5. Adagrad - For sparse data
optimizer_adagrad = optim.Adagrad(model.parameters(), lr=0.01)

# Using optimizer
optimizer = optim.Adam(model.parameters(), lr=0.001)

# Training step
x = torch.randn(5, 10)
y = torch.randint(0, 2, (5,))

output = model(x)
criterion = nn.CrossEntropyLoss()
loss = criterion(output, y)

optimizer.zero_grad()  # Clear gradients
loss.backward()        # Compute gradients
optimizer.step()       # Update weights

# Learning rate scheduling
scheduler = optim.lr_scheduler.StepLR(optimizer, step_size=5, gamma=0.1)
for epoch in range(10):
    # Training code...
    scheduler.step()  # Adjust learning rate
    print(f"Epoch {epoch}, LR: {optimizer.param_groups[0]['lr']}")
```

**Quick guide**:
- **Adam/AdamW**: Default choice (works well in most cases)
- **SGD + Momentum**: When you have time to tune hyperparameters
- **AdamW**: For transformers and large models
- **RMSprop**: For RNNs/LSTMs

### Q13: How do you implement dropout for regularization?
**A:** Dropout randomly zeros out neurons during training to prevent overfitting.

**Example**:
```python
import torch
import torch.nn as nn

class NetworkWithDropout(nn.Module):
    def __init__(self):
        super().__init__()
        self.fc1 = nn.Linear(100, 50)
        self.dropout1 = nn.Dropout(p=0.5)  # Drop 50% of neurons
        self.fc2 = nn.Linear(50, 20)
        self.dropout2 = nn.Dropout(p=0.3)  # Drop 30% of neurons
        self.fc3 = nn.Linear(20, 10)

    def forward(self, x):
        x = torch.relu(self.fc1(x))
        x = self.dropout1(x)  # Apply dropout
        x = torch.relu(self.fc2(x))
        x = self.dropout2(x)
        x = self.fc3(x)
        return x

model = NetworkWithDropout()

# Training mode (dropout active)
model.train()
x_train = torch.randn(5, 100)
output_train = model(x_train)
print(f"Training output shape: {output_train.shape}")

# Evaluation mode (dropout inactive)
model.eval()
x_test = torch.randn(5, 100)
with torch.no_grad():  # Disable gradient computation
    output_test = model(x_test)
print(f"Test output shape: {output_test.shape}")

# Compare outputs (will be different due to dropout)
model.train()
out1 = model(x_train)
out2 = model(x_train)
print(f"Same input, different outputs in train mode: {not torch.equal(out1, out2)}")

model.eval()
with torch.no_grad():
    out1 = model(x_test)
    out2 = model(x_test)
print(f"Same input, same outputs in eval mode: {torch.equal(out1, out2)}")
```

**Tips**:
- Use `model.train()` during training
- Use `model.eval()` during inference
- Typical dropout rates: 0.1-0.5
- Don't use dropout on output layer

### Q14: How do you implement batch normalization?
**A:** Batch normalization normalizes layer inputs for faster training.

**Example**:
```python
import torch
import torch.nn as nn

class NetworkWithBatchNorm(nn.Module):
    def __init__(self):
        super().__init__()
        self.fc1 = nn.Linear(784, 256)
        self.bn1 = nn.BatchNorm1d(256)  # For fully connected layers
        self.fc2 = nn.Linear(256, 128)
        self.bn2 = nn.BatchNorm1d(128)
        self.fc3 = nn.Linear(128, 10)

    def forward(self, x):
        x = self.fc1(x)
        x = self.bn1(x)  # Normalize before activation
        x = torch.relu(x)

        x = self.fc2(x)
        x = self.bn2(x)
        x = torch.relu(x)

        x = self.fc3(x)
        return x

model = NetworkWithBatchNorm()

# Example usage
x = torch.randn(32, 784)  # Batch of 32 samples

# Training mode
model.train()
output = model(x)
print(f"Output shape: {output.shape}")

# Batch statistics are tracked during training
print(f"Running mean: {model.bn1.running_mean[:5]}")
print(f"Running var: {model.bn1.running_var[:5]}")

# For CNNs, use BatchNorm2d
class CNN(nn.Module):
    def __init__(self):
        super().__init__()
        self.conv1 = nn.Conv2d(3, 32, kernel_size=3)
        self.bn1 = nn.BatchNorm2d(32)  # For conv layers

    def forward(self, x):
        x = self.conv1(x)
        x = self.bn1(x)
        x = torch.relu(x)
        return x
```

**Tips**:
- Place BN before or after activation (before is more common)
- Use `BatchNorm1d` for fully connected layers
- Use `BatchNorm2d` for convolutional layers
- Helps with training stability and convergence

### Q15: How do you save and load models?
**A:** PyTorch provides multiple ways to save/load models.

**Example**:
```python
import torch
import torch.nn as nn

# Define model
class MyModel(nn.Module):
    def __init__(self):
        super().__init__()
        self.fc1 = nn.Linear(10, 20)
        self.fc2 = nn.Linear(20, 2)

    def forward(self, x):
        x = torch.relu(self.fc1(x))
        x = self.fc2(x)
        return x

model = MyModel()
optimizer = torch.optim.Adam(model.parameters(), lr=0.001)

# Method 1: Save entire model (not recommended)
torch.save(model, 'model_complete.pth')
# Load
# loaded_model = torch.load('model_complete.pth')

# Method 2: Save state dict (recommended)
torch.save(model.state_dict(), 'model_weights.pth')
# Load
new_model = MyModel()
new_model.load_state_dict(torch.load('model_weights.pth'))
new_model.eval()

# Method 3: Save checkpoint (with optimizer, epoch, etc.)
checkpoint = {
    'epoch': 10,
    'model_state_dict': model.state_dict(),
    'optimizer_state_dict': optimizer.state_dict(),
    'loss': 0.5,
}
torch.save(checkpoint, 'checkpoint.pth')

# Load checkpoint
checkpoint = torch.load('checkpoint.pth')
model.load_state_dict(checkpoint['model_state_dict'])
optimizer.load_state_dict(checkpoint['optimizer_state_dict'])
epoch = checkpoint['epoch']
loss = checkpoint['loss']

print(f"Resumed from epoch {epoch} with loss {loss}")

# Save for different device
# Save on GPU, load on CPU
torch.save(model.state_dict(), 'model.pth')
model = MyModel()
model.load_state_dict(torch.load('model.pth', map_location=torch.device('cpu')))
```

**Best practices**:
- Use `state_dict()` for flexibility
- Save checkpoints during training
- Include optimizer state for resuming training
- Use `map_location` when loading on different device

### Q16: How do you implement early stopping?
**A:** Stop training when validation loss stops improving.

**Example**:
```python
import torch
import torch.nn as nn
import numpy as np

class EarlyStopping:
    def __init__(self, patience=5, min_delta=0, path='best_model.pth'):
        self.patience = patience
        self.min_delta = min_delta
        self.path = path
        self.counter = 0
        self.best_loss = None
        self.early_stop = False

    def __call__(self, val_loss, model):
        if self.best_loss is None:
            self.best_loss = val_loss
            self.save_checkpoint(model)
        elif val_loss > self.best_loss - self.min_delta:
            self.counter += 1
            print(f'EarlyStopping counter: {self.counter}/{self.patience}')
            if self.counter >= self.patience:
                self.early_stop = True
        else:
            self.best_loss = val_loss
            self.save_checkpoint(model)
            self.counter = 0

    def save_checkpoint(self, model):
        torch.save(model.state_dict(), self.path)
        print(f'Validation loss decreased. Saving model to {self.path}')

# Usage example
class SimpleModel(nn.Module):
    def __init__(self):
        super().__init__()
        self.fc = nn.Linear(10, 1)

    def forward(self, x):
        return self.fc(x)

model = SimpleModel()
optimizer = torch.optim.Adam(model.parameters(), lr=0.01)
criterion = nn.MSELoss()
early_stopping = EarlyStopping(patience=3)

# Dummy data
X_train = torch.randn(100, 10)
y_train = torch.randn(100, 1)
X_val = torch.randn(20, 10)
y_val = torch.randn(20, 1)

# Training loop with early stopping
for epoch in range(50):
    # Training
    model.train()
    optimizer.zero_grad()
    train_pred = model(X_train)
    train_loss = criterion(train_pred, y_train)
    train_loss.backward()
    optimizer.step()

    # Validation
    model.eval()
    with torch.no_grad():
        val_pred = model(X_val)
        val_loss = criterion(val_pred, y_val)

    print(f'Epoch {epoch}: Train Loss = {train_loss.item():.4f}, Val Loss = {val_loss.item():.4f}')

    # Early stopping check
    early_stopping(val_loss.item(), model)
    if early_stopping.early_stop:
        print(f"Early stopping triggered at epoch {epoch}")
        break

# Load best model
model.load_state_dict(torch.load('best_model.pth'))
```

### Q17: How do you implement learning rate scheduling?
**A:** Adjust learning rate during training for better convergence.

**Example**:
```python
import torch
import torch.optim as optim
import matplotlib.pyplot as plt

model = torch.nn.Linear(10, 2)
optimizer = optim.Adam(model.parameters(), lr=0.1)

# 1. StepLR - reduce LR every few epochs
scheduler1 = optim.lr_scheduler.StepLR(optimizer, step_size=5, gamma=0.5)

# 2. MultiStepLR - reduce at specific epochs
scheduler2 = optim.lr_scheduler.MultiStepLR(optimizer, milestones=[10, 20, 30], gamma=0.1)

# 3. ExponentialLR - exponential decay
scheduler3 = optim.lr_scheduler.ExponentialLR(optimizer, gamma=0.95)

# 4. CosineAnnealingLR - cosine annealing
scheduler4 = optim.lr_scheduler.CosineAnnealingLR(optimizer, T_max=50, eta_min=0.001)

# 5. ReduceLROnPlateau - reduce when metric plateaus
scheduler5 = optim.lr_scheduler.ReduceLROnPlateau(optimizer, mode='min', factor=0.5, patience=3)

# Example usage
scheduler = optim.lr_scheduler.CosineAnnealingLR(optimizer, T_max=30)
lrs = []

for epoch in range(30):
    # Training step
    optimizer.zero_grad()
    # ... training code ...
    optimizer.step()

    # Record learning rate
    lrs.append(optimizer.param_groups[0]['lr'])

    # Update learning rate
    scheduler.step()

    print(f"Epoch {epoch}, LR: {optimizer.param_groups[0]['lr']:.6f}")

# Plot learning rate schedule
plt.plot(lrs)
plt.xlabel('Epoch')
plt.ylabel('Learning Rate')
plt.title('Learning Rate Schedule')
plt.grid(True)
# plt.show()  # Uncomment to display

# Using ReduceLROnPlateau
scheduler_plateau = optim.lr_scheduler.ReduceLROnPlateau(optimizer, mode='min', patience=2)
for epoch in range(10):
    # ... training ...
    val_loss = torch.rand(1).item()  # Dummy validation loss
    scheduler_plateau.step(val_loss)  # Pass validation metric
```

### Q18: How do you implement gradient clipping?
**A:** Prevent exploding gradients by clipping gradient norms.

**Example**:
```python
import torch
import torch.nn as nn

class RNNModel(nn.Module):
    def __init__(self, input_size, hidden_size, output_size):
        super().__init__()
        self.rnn = nn.RNN(input_size, hidden_size, batch_first=True)
        self.fc = nn.Linear(hidden_size, output_size)

    def forward(self, x):
        out, hidden = self.rnn(x)
        out = self.fc(out[:, -1, :])  # Last time step
        return out

model = RNNModel(10, 20, 2)
optimizer = torch.optim.Adam(model.parameters(), lr=0.01)
criterion = nn.CrossEntropyLoss()

# Dummy data
x = torch.randn(32, 50, 10)  # [batch, sequence, features]
y = torch.randint(0, 2, (32,))

# Training with gradient clipping
optimizer.zero_grad()
output = model(x)
loss = criterion(output, y)
loss.backward()

# Method 1: Clip by norm (most common)
max_norm = 1.0
torch.nn.utils.clip_grad_norm_(model.parameters(), max_norm)

# Method 2: Clip by value
# torch.nn.utils.clip_grad_value_(model.parameters(), clip_value=0.5)

optimizer.step()

# Check gradient norms
total_norm = 0
for p in model.parameters():
    if p.grad is not None:
        param_norm = p.grad.data.norm(2)
        total_norm += param_norm.item() ** 2
total_norm = total_norm ** 0.5
print(f"Total gradient norm: {total_norm:.4f}")

# Example in training loop
for epoch in range(5):
    optimizer.zero_grad()
    output = model(x)
    loss = criterion(output, y)
    loss.backward()

    # Clip gradients
    torch.nn.utils.clip_grad_norm_(model.parameters(), max_norm=1.0)

    optimizer.step()
    print(f"Epoch {epoch}, Loss: {loss.item():.4f}")
```

**When to use**:
- Training RNNs/LSTMs (prevent exploding gradients)
- Training very deep networks
- When loss suddenly spikes to infinity
- Common max_norm values: 0.5 to 5.0

### Q19: How do you implement custom layers?
**A:** Extend `nn.Module` to create custom layers.

**Example**:
```python
import torch
import torch.nn as nn
import torch.nn.functional as F

# Simple custom layer
class CustomLinear(nn.Module):
    def __init__(self, in_features, out_features):
        super().__init__()
        self.weight = nn.Parameter(torch.randn(out_features, in_features))
        self.bias = nn.Parameter(torch.zeros(out_features))

    def forward(self, x):
        return F.linear(x, self.weight, self.bias)

# Custom activation
class Swish(nn.Module):
    def forward(self, x):
        return x * torch.sigmoid(x)

# Custom layer with learnable parameter
class ScaleLayer(nn.Module):
    def __init__(self, size):
        super().__init__()
        self.scale = nn.Parameter(torch.ones(size))

    def forward(self, x):
        return x * self.scale

# Attention layer (simplified)
class SimpleAttention(nn.Module):
    def __init__(self, hidden_size):
        super().__init__()
        self.query = nn.Linear(hidden_size, hidden_size)
        self.key = nn.Linear(hidden_size, hidden_size)
        self.value = nn.Linear(hidden_size, hidden_size)

    def forward(self, x):
        # x shape: [batch, seq_len, hidden_size]
        Q = self.query(x)
        K = self.key(x)
        V = self.value(x)

        # Attention scores
        scores = torch.matmul(Q, K.transpose(-2, -1)) / (K.size(-1) ** 0.5)
        attention = F.softmax(scores, dim=-1)

        # Apply attention to values
        output = torch.matmul(attention, V)
        return output

# Using custom layers
class CustomNetwork(nn.Module):
    def __init__(self):
        super().__init__()
        self.custom_linear = CustomLinear(10, 20)
        self.swish = Swish()
        self.scale = ScaleLayer(20)
        self.attention = SimpleAttention(20)
        self.fc = nn.Linear(20, 2)

    def forward(self, x):
        x = self.custom_linear(x)
        x = self.swish(x)
        x = self.scale(x)

        # Add sequence dimension for attention
        x = x.unsqueeze(1)  # [batch, 1, features]
        x = self.attention(x)
        x = x.squeeze(1)

        x = self.fc(x)
        return x

# Test
model = CustomNetwork()
x = torch.randn(5, 10)
output = model(x)
print(f"Output shape: {output.shape}")

# Check parameters
for name, param in model.named_parameters():
    print(f"{name}: {param.shape}")
```

### Q20: How do you handle imbalanced datasets?
**A:** Use weighted loss, resampling, or data augmentation.

**Example**:
```python
import torch
import torch.nn as nn
from torch.utils.data import WeightedRandomSampler, DataLoader, TensorDataset

# Sample imbalanced dataset
# Class 0: 900 samples, Class 1: 100 samples
X = torch.randn(1000, 10)
y = torch.cat([torch.zeros(900), torch.ones(100)]).long()

# Method 1: Weighted Loss
class_counts = torch.bincount(y)
class_weights = 1.0 / class_counts.float()
print(f"Class weights: {class_weights}")

criterion = nn.CrossEntropyLoss(weight=class_weights)

# Method 2: Weighted Sampler
samples_weight = torch.tensor([class_weights[t] for t in y])
sampler = WeightedRandomSampler(
    weights=samples_weight,
    num_samples=len(samples_weight),
    replacement=True
)

dataset = TensorDataset(X, y)
dataloader = DataLoader(dataset, batch_size=32, sampler=sampler)

# Check class distribution in batches
class_distribution = []
for batch_x, batch_y in dataloader:
    counts = torch.bincount(batch_y, minlength=2)
    class_distribution.append(counts.numpy())
    if len(class_distribution) == 5:  # Check first 5 batches
        break

print("Class distribution in sampled batches:")
for i, dist in enumerate(class_distribution):
    print(f"Batch {i}: Class 0 = {dist[0]}, Class 1 = {dist[1]}")

# Method 3: Focal Loss (for severe imbalance)
class FocalLoss(nn.Module):
    def __init__(self, alpha=0.25, gamma=2.0):
        super().__init__()
        self.alpha = alpha
        self.gamma = gamma

    def forward(self, inputs, targets):
        ce_loss = nn.CrossEntropyLoss(reduction='none')(inputs, targets)
        pt = torch.exp(-ce_loss)
        focal_loss = self.alpha * (1 - pt) ** self.gamma * ce_loss
        return focal_loss.mean()

focal_criterion = FocalLoss(alpha=0.25, gamma=2.0)

# Example usage
model = nn.Linear(10, 2)
optimizer = torch.optim.Adam(model.parameters())

for batch_x, batch_y in dataloader:
    optimizer.zero_grad()
    outputs = model(batch_x)
    loss = focal_criterion(outputs, batch_y)
    loss.backward()
    optimizer.step()
    break  # Just one step for example

print(f"Loss: {loss.item():.4f}")
```

---

## Section 3: Advanced Techniques (Q21-Q30)

### Q21: How do you implement mixed precision training?
**A:** Use automatic mixed precision (AMP) to train faster with less memory.

**Example**:
```python
import torch
import torch.nn as nn
from torch.cuda.amp import autocast, GradScaler

# Simple model
class Model(nn.Module):
    def __init__(self):
        super().__init__()
        self.fc1 = nn.Linear(1000, 500)
        self.fc2 = nn.Linear(500, 10)

    def forward(self, x):
        x = torch.relu(self.fc1(x))
        x = self.fc2(x)
        return x

# Setup
device = torch.device('cuda' if torch.cuda.is_available() else 'cpu')
model = Model().to(device)
optimizer = torch.optim.Adam(model.parameters(), lr=0.001)
criterion = nn.CrossEntropyLoss()
scaler = GradScaler()  # For gradient scaling

# Dummy data
x = torch.randn(32, 1000).to(device)
y = torch.randint(0, 10, (32,)).to(device)

# Training loop with mixed precision
for epoch in range(3):
    optimizer.zero_grad()

    # Forward pass with autocast
    with autocast():
        outputs = model(x)
        loss = criterion(outputs, y)

    # Backward pass with scaling
    scaler.scale(loss).backward()
    scaler.step(optimizer)
    scaler.update()

    print(f"Epoch {epoch}, Loss: {loss.item():.4f}")

# Without mixed precision (for comparison)
# for epoch in range(3):
#     optimizer.zero_grad()
#     outputs = model(x)
#     loss = criterion(outputs, y)
#     loss.backward()
#     optimizer.step()
```

**Benefits**:
- 2-3x faster training on modern GPUs
- Reduced memory usage
- No significant accuracy loss

### Q22: How do you implement gradient accumulation?
**A:** Simulate larger batch sizes by accumulating gradients.

**Example**:
```python
import torch
import torch.nn as nn

model = nn.Linear(10, 2)
optimizer = torch.optim.Adam(model.parameters(), lr=0.001)
criterion = nn.CrossEntropyLoss()

# Settings
actual_batch_size = 4
accumulation_steps = 4
effective_batch_size = actual_batch_size * accumulation_steps  # 16

# Dummy data
X = torch.randn(100, 10)
y = torch.randint(0, 2, (100,))

# Training with gradient accumulation
model.train()
optimizer.zero_grad()

for i in range(0, len(X), actual_batch_size):
    # Get small batch
    batch_x = X[i:i+actual_batch_size]
    batch_y = y[i:i+actual_batch_size]

    # Forward pass
    outputs = model(batch_x)
    loss = criterion(outputs, batch_y)

    # Scale loss by accumulation steps
    loss = loss / accumulation_steps

    # Backward pass (accumulates gradients)
    loss.backward()

    # Update weights every accumulation_steps
    if (i // actual_batch_size + 1) % accumulation_steps == 0:
        optimizer.step()
        optimizer.zero_grad()
        print(f"Step {i//actual_batch_size}, Loss: {loss.item() * accumulation_steps:.4f}")

# Don't forget last update if data doesn't divide evenly
if (len(X) // actual_batch_size) % accumulation_steps != 0:
    optimizer.step()
    optimizer.zero_grad()
```

**Use when**:
- GPU memory limited
- Want larger effective batch size
- Training large models (LLMs)

### Q23: How do you implement model ensembling?
**A:** Combine multiple models for better predictions.

**Example**:
```python
import torch
import torch.nn as nn

class SimpleModel(nn.Module):
    def __init__(self, hidden_size):
        super().__init__()
        self.fc1 = nn.Linear(10, hidden_size)
        self.fc2 = nn.Linear(hidden_size, 2)

    def forward(self, x):
        x = torch.relu(self.fc1(x))
        return self.fc2(x)

# Create ensemble of models
ensemble = [
    SimpleModel(hidden_size=20),
    SimpleModel(hidden_size=30),
    SimpleModel(hidden_size=25),
]

# Train each model (simplified - normally train differently)
for i, model in enumerate(ensemble):
    print(f"Training model {i+1}...")
    # Training code here...

# Inference with ensemble
def ensemble_predict(models, x):
    predictions = []

    for model in models:
        model.eval()
        with torch.no_grad():
            pred = model(x)
            predictions.append(pred)

    # Average predictions
    ensemble_pred = torch.stack(predictions).mean(dim=0)
    return ensemble_pred

# Weighted ensemble
def weighted_ensemble_predict(models, x, weights):
    predictions = []

    for model in models:
        model.eval()
        with torch.no_grad():
            pred = model(x)
            predictions.append(pred)

    # Weighted average
    weighted_pred = sum(w * p for w, p in zip(weights, predictions))
    return weighted_pred

# Test
x_test = torch.randn(5, 10)

# Simple average
pred_avg = ensemble_predict(ensemble, x_test)
print(f"Ensemble prediction shape: {pred_avg.shape}")

# Weighted average (models with better validation perform get higher weight)
weights = [0.5, 0.3, 0.2]  # Based on validation performance
pred_weighted = weighted_ensemble_predict(ensemble, x_test, weights)
print(f"Weighted prediction shape: {pred_weighted.shape}")

# Voting for classification
def ensemble_vote(models, x):
    predictions = []

    for model in models:
        model.eval()
        with torch.no_grad():
            pred = model(x).argmax(dim=1)
            predictions.append(pred)

    # Majority voting
    predictions = torch.stack(predictions)
    votes = torch.mode(predictions, dim=0).values
    return votes

votes = ensemble_vote(ensemble, x_test)
print(f"Voting result: {votes}")
```

### Q24: How do you freeze and unfreeze layers?
**A:** Control which layers are trainable for transfer learning.

**Example**:
```python
import torch
import torch.nn as nn

class PretrainedModel(nn.Module):
    def __init__(self):
        super().__init__()
        # Pretrained feature extractor
        self.features = nn.Sequential(
            nn.Linear(100, 50),
            nn.ReLU(),
            nn.Linear(50, 20),
            nn.ReLU()
        )
        # New classifier head
        self.classifier = nn.Sequential(
            nn.Linear(20, 10),
            nn.Linear(10, 2)
        )

    def forward(self, x):
        x = self.features(x)
        x = self.classifier(x)
        return x

model = PretrainedModel()

# Method 1: Freeze all layers
for param in model.parameters():
    param.requires_grad = False

# Unfreeze only classifier
for param in model.classifier.parameters():
    param.requires_grad = True

# Method 2: Freeze specific layers
for param in model.features.parameters():
    param.requires_grad = False

# Check which parameters are trainable
print("Trainable parameters:")
for name, param in model.named_parameters():
    if param.requires_grad:
        print(f"  {name}: {param.shape}")

# Method 3: Gradual unfreezing
def unfreeze_layers(model, num_layers):
    """Unfreeze last num_layers"""
    layers = list(model.features.children())

    # Freeze all first
    for layer in layers:
        for param in layer.parameters():
            param.requires_grad = False

    # Unfreeze last num_layers
    for layer in layers[-num_layers:]:
        for param in layer.parameters():
            param.requires_grad = True

# Unfreeze last 1 layer
unfreeze_layers(model, num_layers=1)

# Count trainable parameters
trainable = sum(p.numel() for p in model.parameters() if p.requires_grad)
total = sum(p.numel() for p in model.parameters())
print(f"Trainable: {trainable}/{total} ({100*trainable/total:.1f}%)")

# Optimizer only for trainable parameters
optimizer = torch.optim.Adam(
    filter(lambda p: p.requires_grad, model.parameters()),
    lr=0.001
)

# Or specify different learning rates
optimizer = torch.optim.Adam([
    {'params': model.features.parameters(), 'lr': 1e-5},
    {'params': model.classifier.parameters(), 'lr': 1e-3}
])
```

### Q25: How do you implement attention mechanism?
**A:** Attention helps models focus on relevant parts of input.

**Example**:
```python
import torch
import torch.nn as nn
import torch.nn.functional as F

# Simple self-attention
class SelfAttention(nn.Module):
    def __init__(self, embed_size, heads=8):
        super().__init__()
        self.embed_size = embed_size
        self.heads = heads
        self.head_dim = embed_size // heads

        assert self.head_dim * heads == embed_size, "Embed size must be divisible by heads"

        self.values = nn.Linear(embed_size, embed_size, bias=False)
        self.keys = nn.Linear(embed_size, embed_size, bias=False)
        self.queries = nn.Linear(embed_size, embed_size, bias=False)
        self.fc_out = nn.Linear(embed_size, embed_size)

    def forward(self, values, keys, query, mask=None):
        N = query.shape[0]  # Batch size
        value_len, key_len, query_len = values.shape[1], keys.shape[1], query.shape[1]

        # Linear transformations
        values = self.values(values)
        keys = self.keys(keys)
        queries = self.queries(query)

        # Split into multiple heads
        values = values.reshape(N, value_len, self.heads, self.head_dim)
        keys = keys.reshape(N, key_len, self.heads, self.head_dim)
        queries = queries.reshape(N, query_len, self.heads, self.head_dim)

        # Attention scores
        energy = torch.einsum("nqhd,nkhd->nhqk", [queries, keys])

        if mask is not None:
            energy = energy.masked_fill(mask == 0, float("-1e20"))

        attention = F.softmax(energy / (self.embed_size ** (1/2)), dim=3)

        # Apply attention to values
        out = torch.einsum("nhql,nlhd->nqhd", [attention, values])
        out = out.reshape(N, query_len, self.embed_size)

        out = self.fc_out(out)
        return out

# Simpler attention for sequence
class SimpleAttention(nn.Module):
    def __init__(self, hidden_size):
        super().__init__()
        self.attention = nn.Linear(hidden_size, 1)

    def forward(self, encoder_outputs):
        # encoder_outputs: [batch, seq_len, hidden_size]

        # Calculate attention weights
        attn_weights = self.attention(encoder_outputs)  # [batch, seq_len, 1]
        attn_weights = F.softmax(attn_weights, dim=1)

        # Apply attention weights
        context = torch.sum(attn_weights * encoder_outputs, dim=1)  # [batch, hidden_size]

        return context, attn_weights

# Test self-attention
batch_size, seq_len, embed_size = 2, 10, 512
attention = SelfAttention(embed_size, heads=8)

x = torch.randn(batch_size, seq_len, embed_size)
output = attention(x, x, x)
print(f"Self-attention output shape: {output.shape}")

# Test simple attention
simple_attn = SimpleAttention(hidden_size=256)
encoder_out = torch.randn(4, 10, 256)
context, weights = simple_attn(encoder_out)
print(f"Context shape: {context.shape}")
print(f"Attention weights shape: {weights.shape}")
```

### Q26: How do you implement learning rate warmup?
**A:** Gradually increase learning rate at the start of training.

**Example**:
```python
import torch
import torch.nn as nn
import torch.optim as optim

class WarmupScheduler:
    def __init__(self, optimizer, warmup_steps, d_model):
        self.optimizer = optimizer
        self.warmup_steps = warmup_steps
        self.d_model = d_model
        self.current_step = 0

    def step(self):
        self.current_step += 1
        lr = self.get_lr()
        for param_group in self.optimizer.param_groups:
            param_group['lr'] = lr

    def get_lr(self):
        # Formula from "Attention is All You Need"
        arg1 = self.current_step ** (-0.5)
        arg2 = self.current_step * (self.warmup_steps ** (-1.5))
        return (self.d_model ** (-0.5)) * min(arg1, arg2)

# Simple linear warmup
class LinearWarmup:
    def __init__(self, optimizer, warmup_steps, base_lr):
        self.optimizer = optimizer
        self.warmup_steps = warmup_steps
        self.base_lr = base_lr
        self.current_step = 0

    def step(self):
        self.current_step += 1
        if self.current_step < self.warmup_steps:
            lr = self.base_lr * (self.current_step / self.warmup_steps)
        else:
            lr = self.base_lr

        for param_group in self.optimizer.param_groups:
            param_group['lr'] = lr

# Using PyTorch's built-in warmup
model = nn.Linear(10, 2)
optimizer = optim.Adam(model.parameters(), lr=0.001)

# Custom warmup
warmup = LinearWarmup(optimizer, warmup_steps=100, base_lr=0.001)

lrs = []
for step in range(200):
    # Training step
    optimizer.zero_grad()
    # ... forward, backward ...
    optimizer.step()

    # Update learning rate
    warmup.step()
    lrs.append(optimizer.param_groups[0]['lr'])

# Plot learning rate
import matplotlib.pyplot as plt
plt.plot(lrs)
plt.xlabel('Step')
plt.ylabel('Learning Rate')
plt.title('Warmup Schedule')
plt.axvline(x=100, color='r', linestyle='--', label='Warmup End')
plt.legend()
plt.grid(True)
# plt.show()

# Combining warmup with scheduler
from torch.optim.lr_scheduler import CosineAnnealingLR

class WarmupCosine:
    def __init__(self, optimizer, warmup_steps, total_steps, base_lr, min_lr=0):
        self.optimizer = optimizer
        self.warmup_steps = warmup_steps
        self.total_steps = total_steps
        self.base_lr = base_lr
        self.min_lr = min_lr
        self.current_step = 0

    def step(self):
        self.current_step += 1

        if self.current_step < self.warmup_steps:
            # Linear warmup
            lr = self.base_lr * (self.current_step / self.warmup_steps)
        else:
            # Cosine annealing
            progress = (self.current_step - self.warmup_steps) / (self.total_steps - self.warmup_steps)
            lr = self.min_lr + (self.base_lr - self.min_lr) * 0.5 * (1 + torch.cos(torch.tensor(progress * 3.14159)))

        for param_group in self.optimizer.param_groups:
            param_group['lr'] = lr.item() if torch.is_tensor(lr) else lr

# Test combined schedule
warmup_cosine = WarmupCosine(optimizer, warmup_steps=50, total_steps=200, base_lr=0.001)
lrs_combined = []
for step in range(200):
    warmup_cosine.step()
    lrs_combined.append(optimizer.param_groups[0]['lr'])

plt.figure()
plt.plot(lrs_combined)
plt.xlabel('Step')
plt.ylabel('Learning Rate')
plt.title('Warmup + Cosine Annealing')
plt.grid(True)
# plt.show()
```

### Q27: How do you implement residual connections?
**A:** Residual connections help with gradient flow in deep networks.

**Example**:
```python
import torch
import torch.nn as nn

# Simple residual block
class ResidualBlock(nn.Module):
    def __init__(self, channels):
        super().__init__()
        self.conv1 = nn.Conv2d(channels, channels, kernel_size=3, padding=1)
        self.bn1 = nn.BatchNorm2d(channels)
        self.conv2 = nn.Conv2d(channels, channels, kernel_size=3, padding=1)
        self.bn2 = nn.BatchNorm2d(channels)

    def forward(self, x):
        residual = x  # Save input

        out = self.conv1(x)
        out = self.bn1(out)
        out = torch.relu(out)

        out = self.conv2(out)
        out = self.bn2(out)

        out += residual  # Add residual connection
        out = torch.relu(out)

        return out

# Residual block with dimension change
class ResidualBlockWithProjection(nn.Module):
    def __init__(self, in_channels, out_channels, stride=1):
        super().__init__()
        self.conv1 = nn.Conv2d(in_channels, out_channels, kernel_size=3,
                              stride=stride, padding=1)
        self.bn1 = nn.BatchNorm2d(out_channels)
        self.conv2 = nn.Conv2d(out_channels, out_channels, kernel_size=3, padding=1)
        self.bn2 = nn.BatchNorm2d(out_channels)

        # Projection shortcut when dimensions change
        self.shortcut = nn.Sequential()
        if stride != 1 or in_channels != out_channels:
            self.shortcut = nn.Sequential(
                nn.Conv2d(in_channels, out_channels, kernel_size=1, stride=stride),
                nn.BatchNorm2d(out_channels)
            )

    def forward(self, x):
        residual = self.shortcut(x)

        out = self.conv1(x)
        out = self.bn1(out)
        out = torch.relu(out)

        out = self.conv2(out)
        out = self.bn2(out)

        out += residual
        out = torch.relu(out)

        return out

# For fully connected layers
class FCResidualBlock(nn.Module):
    def __init__(self, hidden_size, dropout=0.1):
        super().__init__()
        self.fc1 = nn.Linear(hidden_size, hidden_size)
        self.fc2 = nn.Linear(hidden_size, hidden_size)
        self.dropout = nn.Dropout(dropout)
        self.norm = nn.LayerNorm(hidden_size)

    def forward(self, x):
        residual = x

        out = self.fc1(x)
        out = torch.relu(out)
        out = self.dropout(out)
        out = self.fc2(out)
        out = self.dropout(out)

        out += residual  # Residual connection
        out = self.norm(out)  # Layer norm after residual

        return out

# Simple ResNet
class SimpleResNet(nn.Module):
    def __init__(self, num_classes=10):
        super().__init__()
        self.conv1 = nn.Conv2d(3, 64, kernel_size=7, stride=2, padding=3)
        self.bn1 = nn.BatchNorm2d(64)
        self.maxpool = nn.MaxPool2d(kernel_size=3, stride=2, padding=1)

        self.layer1 = self._make_layer(64, 64, 2)
        self.layer2 = self._make_layer(64, 128, 2, stride=2)

        self.avgpool = nn.AdaptiveAvgPool2d((1, 1))
        self.fc = nn.Linear(128, num_classes)

    def _make_layer(self, in_channels, out_channels, num_blocks, stride=1):
        layers = []
        layers.append(ResidualBlockWithProjection(in_channels, out_channels, stride))
        for _ in range(1, num_blocks):
            layers.append(ResidualBlock(out_channels))
        return nn.Sequential(*layers)

    def forward(self, x):
        x = self.conv1(x)
        x = self.bn1(x)
        x = torch.relu(x)
        x = self.maxpool(x)

        x = self.layer1(x)
        x = self.layer2(x)

        x = self.avgpool(x)
        x = torch.flatten(x, 1)
        x = self.fc(x)

        return x

# Test
model = SimpleResNet(num_classes=10)
x = torch.randn(2, 3, 224, 224)
output = model(x)
print(f"Output shape: {output.shape}")

# Test FC residual
fc_block = FCResidualBlock(hidden_size=512)
x_fc = torch.randn(32, 512)
output_fc = fc_block(x_fc)
print(f"FC output shape: {output_fc.shape}")
```

### Q28: How do you implement model quantization?
**A:** Reduce model size and inference time using quantization.

**Example**:
```python
import torch
import torch.nn as nn
import torch.quantization

# Simple model
class SimpleModel(nn.Module):
    def __init__(self):
        super().__init__()
        self.quant = torch.quantization.QuantStub()
        self.conv1 = nn.Conv2d(3, 32, 3)
        self.relu = nn.ReLU()
        self.fc = nn.Linear(32 * 30 * 30, 10)
        self.dequant = torch.quantization.DeQuantStub()

    def forward(self, x):
        x = self.quant(x)
        x = self.conv1(x)
        x = self.relu(x)
        x = torch.flatten(x, 1)
        x = self.fc(x)
        x = self.dequant(x)
        return x

# 1. Post-Training Static Quantization
model_fp32 = SimpleModel()
model_fp32.eval()

# Fuse modules for better quantization
model_fp32_fused = torch.quantization.fuse_modules(
    model_fp32,
    [['conv1', 'relu']]
)

# Specify quantization configuration
model_fp32_fused.qconfig = torch.quantization.get_default_qconfig('fbgemm')

# Prepare for quantization
model_fp32_prepared = torch.quantization.prepare(model_fp32_fused)

# Calibrate with representative data
dummy_input = torch.randn(10, 3, 32, 32)
model_fp32_prepared(dummy_input)

# Convert to quantized model
model_int8 = torch.quantization.convert(model_fp32_prepared)

# Compare sizes
def print_size_of_model(model, label=""):
    torch.save(model.state_dict(), "temp.p")
    import os
    size = os.path.getsize("temp.p") / 1e6
    print(f"Size of {label}: {size:.2f} MB")
    os.remove("temp.p")

print_size_of_model(model_fp32, "FP32")
print_size_of_model(model_int8, "INT8")

# 2. Dynamic Quantization (simpler, for LSTMs/Linear layers)
class LSTMModel(nn.Module):
    def __init__(self):
        super().__init__()
        self.lstm = nn.LSTM(100, 50, num_layers=2)
        self.fc = nn.Linear(50, 10)

    def forward(self, x):
        x, _ = self.lstm(x)
        x = self.fc(x[:, -1, :])
        return x

lstm_model = LSTMModel()
quantized_lstm = torch.quantization.quantize_dynamic(
    lstm_model,
    {nn.LSTM, nn.Linear},  # Layers to quantize
    dtype=torch.qint8
)

print_size_of_model(lstm_model, "Original LSTM")
print_size_of_model(quantized_lstm, "Quantized LSTM")

# Test inference
x = torch.randn(32, 10, 100)
output = quantized_lstm(x)
print(f"Quantized output shape: {output.shape}")

# 3. Quantization-Aware Training (QAT)
class ModelForQAT(nn.Module):
    def __init__(self):
        super().__init__()
        self.quant = torch.quantization.QuantStub()
        self.fc1 = nn.Linear(10, 20)
        self.relu = nn.ReLU()
        self.fc2 = nn.Linear(20, 2)
        self.dequant = torch.quantization.DeQuantStub()

    def forward(self, x):
        x = self.quant(x)
        x = self.fc1(x)
        x = self.relu(x)
        x = self.fc2(x)
        x = self.dequant(x)
        return x

qat_model = ModelForQAT()
qat_model.qconfig = torch.quantization.get_default_qat_qconfig('fbgemm')
qat_model_prepared = torch.quantization.prepare_qat(qat_model)

# Train with fake quantization
# ... training loop ...

# Convert to actual quantized model
qat_model_quantized = torch.quantization.convert(qat_model_prepared)
```

### Q29: How do you use PyTorch Lightning?
**A:** PyTorch Lightning simplifies training with less boilerplate.

**Example**:
```python
import torch
import torch.nn as nn
import torch.nn.functional as F
from torch.utils.data import DataLoader, TensorDataset
import pytorch_lightning as pl

# Define model as LightningModule
class LitModel(pl.LightningModule):
    def __init__(self, input_size=10, hidden_size=20, output_size=2):
        super().__init__()
        self.fc1 = nn.Linear(input_size, hidden_size)
        self.fc2 = nn.Linear(hidden_size, output_size)
        self.save_hyperparameters()

    def forward(self, x):
        x = F.relu(self.fc1(x))
        x = self.fc2(x)
        return x

    def training_step(self, batch, batch_idx):
        x, y = batch
        y_hat = self(x)
        loss = F.cross_entropy(y_hat, y)

        # Log metrics
        self.log('train_loss', loss, prog_bar=True)
        return loss

    def validation_step(self, batch, batch_idx):
        x, y = batch
        y_hat = self(x)
        loss = F.cross_entropy(y_hat, y)
        acc = (y_hat.argmax(dim=1) == y).float().mean()

        self.log('val_loss', loss, prog_bar=True)
        self.log('val_acc', acc, prog_bar=True)

    def configure_optimizers(self):
        optimizer = torch.optim.Adam(self.parameters(), lr=0.001)
        scheduler = torch.optim.lr_scheduler.StepLR(optimizer, step_size=5, gamma=0.1)
        return {
            'optimizer': optimizer,
            'lr_scheduler': scheduler
        }

# Prepare data
X_train = torch.randn(1000, 10)
y_train = torch.randint(0, 2, (1000,))
X_val = torch.randn(200, 10)
y_val = torch.randint(0, 2, (200,))

train_dataset = TensorDataset(X_train, y_train)
val_dataset = TensorDataset(X_val, y_val)

train_loader = DataLoader(train_dataset, batch_size=32, shuffle=True)
val_loader = DataLoader(val_dataset, batch_size=32)

# Initialize model
model = LitModel()

# Setup trainer
trainer = pl.Trainer(
    max_epochs=10,
    accelerator='auto',  # Automatically use GPU if available
    devices=1,
    log_every_n_steps=10,
    enable_checkpointing=True,
    enable_progress_bar=True
)

# Train
trainer.fit(model, train_loader, val_loader)

# Test
# trainer.test(model, test_loader)

# Make predictions
model.eval()
with torch.no_grad():
    predictions = model(X_val[:5])
    print(f"Predictions: {predictions.argmax(dim=1)}")
```

**Benefits**:
- Less boilerplate code
- Automatic GPU/multi-GPU handling
- Built-in logging, checkpointing
- Easy to scale to distributed training

### Q30: How do you debug PyTorch models?
**A:** Common debugging techniques and tools.

**Example**:
```python
import torch
import torch.nn as nn

class DebuggableModel(nn.Module):
    def __init__(self):
        super().__init__()
        self.fc1 = nn.Linear(10, 20)
        self.fc2 = nn.Linear(20, 5)

    def forward(self, x):
        # Add debug prints
        print(f"Input shape: {x.shape}")
        print(f"Input stats: min={x.min():.3f}, max={x.max():.3f}, mean={x.mean():.3f}")

        x = torch.relu(self.fc1(x))
        print(f"After fc1: {x.shape}")

        x = self.fc2(x)
        print(f"Output shape: {x.shape}")

        return x

# 1. Check model architecture
model = DebuggableModel()
print(model)

# 2. Check parameter shapes
for name, param in model.named_parameters():
    print(f"{name}: {param.shape}")

# 3. Use torchsummary
# from torchsummary import summary
# summary(model, input_size=(10,))

# 4. Check for NaN/Inf
def check_nan_inf(tensor, name=""):
    if torch.isnan(tensor).any():
        print(f"NaN detected in {name}!")
    if torch.isinf(tensor).any():
        print(f"Inf detected in {name}!")

x = torch.randn(5, 10)
output = model(x)
check_nan_inf(output, "output")

# 5. Gradient checking
x = torch.randn(5, 10, requires_grad=True)
y = torch.randint(0, 5, (5,))

criterion = nn.CrossEntropyLoss()
optimizer = torch.optim.SGD(model.parameters(), lr=0.01)

optimizer.zero_grad()
output = model(x)
loss = criterion(output, y)
loss.backward()

# Check gradients
print("\nGradient statistics:")
for name, param in model.named_parameters():
    if param.grad is not None:
        grad_norm = param.grad.norm().item()
        print(f"{name}: grad_norm={grad_norm:.4f}")
    else:
        print(f"{name}: No gradient!")

# 6. Check for dead neurons (all outputs zero)
activations = {}
def get_activation(name):
    def hook(model, input, output):
        activations[name] = output.detach()
    return hook

# Register hooks
model.fc1.register_forward_hook(get_activation('fc1'))
model.fc2.register_forward_hook(get_activation('fc2'))

# Forward pass
_ = model(x)

# Check activations
for name, activation in activations.items():
    zeros = (activation == 0).sum().item()
    total = activation.numel()
    print(f"{name}: {zeros}/{total} ({100*zeros/total:.1f}%) zeros")

# 7. Visualize gradients
def plot_grad_flow(named_parameters):
    """Plots gradient flow through different layers"""
    import matplotlib.pyplot as plt

    ave_grads = []
    max_grads = []
    layers = []

    for n, p in named_parameters:
        if p.requires_grad and p.grad is not None:
            layers.append(n)
            ave_grads.append(p.grad.abs().mean().item())
            max_grads.append(p.grad.abs().max().item())

    plt.bar(range(len(max_grads)), max_grads, alpha=0.3, label="max gradient")
    plt.bar(range(len(ave_grads)), ave_grads, alpha=0.3, label="mean gradient")
    plt.xticks(range(len(layers)), layers, rotation=45)
    plt.xlabel("Layers")
    plt.ylabel("Gradient")
    plt.title("Gradient Flow")
    plt.legend()
    plt.tight_layout()
    # plt.show()

# Plot gradient flow
plot_grad_flow(model.named_parameters())

# 8. Memory debugging
if torch.cuda.is_available():
    print(f"\nGPU memory allocated: {torch.cuda.memory_allocated()/1e9:.2f} GB")
    print(f"GPU memory cached: {torch.cuda.memory_reserved()/1e9:.2f} GB")

# 9. Check for common issues
def debug_checklist(model, x, y):
    """Common debugging checks"""
    print("\n=== Debug Checklist ===")

    # Check input shapes
    print(f"✓ Input shape: {x.shape}")

    # Check model in eval mode
    model.eval()
    with torch.no_grad():
        out1 = model(x)
        out2 = model(x)
    print(f"✓ Deterministic in eval mode: {torch.equal(out1, out2)}")

    # Check output shape matches target
    print(f"✓ Output shape {out1.shape} matches target shape {y.shape}: {out1.shape[0] == y.shape[0]}")

    # Check for NaN
    print(f"✓ No NaN in output: {not torch.isnan(out1).any()}")

    # Check parameter updates
    model.train()
    old_params = [p.clone() for p in model.parameters()]

    optimizer = torch.optim.SGD(model.parameters(), lr=0.01)
    optimizer.zero_grad()
    loss = nn.CrossEntropyLoss()(model(x), y)
    loss.backward()
    optimizer.step()

    new_params = list(model.parameters())
    params_changed = any(not torch.equal(old, new) for old, new in zip(old_params, new_params))
    print(f"✓ Parameters updated: {params_changed}")

debug_checklist(model, x, y)
```

---

## Section 4: Working with Transformers (Q31-Q40)

### Q31: How do you load pretrained models from Hugging Face?
**A:** Use the Transformers library to load pretrained models.

**Example**:
```python
from transformers import AutoModel, AutoTokenizer, AutoModelForSequenceClassification
import torch

# 1. Load model and tokenizer
model_name = "bert-base-uncased"
tokenizer = AutoTokenizer.from_pretrained(model_name)
model = AutoModel.from_pretrained(model_name)

# 2. Tokenize text
text = "Hello, how are you?"
inputs = tokenizer(text, return_tensors="pt", padding=True, truncation=True)
print(f"Input IDs: {inputs['input_ids']}")
print(f"Attention mask: {inputs['attention_mask']}")

# 3. Forward pass
outputs = model(**inputs)
last_hidden_state = outputs.last_hidden_state
print(f"Output shape: {last_hidden_state.shape}")  # [batch, seq_len, hidden_size]

# 4. Load model for specific task
classifier = AutoModelForSequenceClassification.from_pretrained(
    "distilbert-base-uncased-finetuned-sst-2-english"  # Sentiment analysis
)

# Make prediction
text = "I love this movie!"
inputs = tokenizer(text, return_tensors="pt")
with torch.no_grad():
    logits = classifier(**inputs).logits
    prediction = torch.argmax(logits, dim=1)
    print(f"Sentiment: {'Positive' if prediction.item() == 1 else 'Negative'}")

# 5. Load LLM for generation
from transformers import AutoModelForCausalLM

# Small model for example
llm = AutoModelForCausalLM.from_pretrained("gpt2")
llm_tokenizer = AutoTokenizer.from_pretrained("gpt2")

prompt = "The future of AI is"
inputs = llm_tokenizer(prompt, return_tensors="pt")

# Generate
outputs = llm.generate(
    inputs['input_ids'],
    max_length=50,
    num_return_sequences=1,
    temperature=0.7,
    do_sample=True
)

generated_text = llm_tokenizer.decode(outputs[0], skip_special_tokens=True)
print(f"Generated: {generated_text}")

# 6. Move to GPU
device = torch.device('cuda' if torch.cuda.is_available() else 'cpu')
model = model.to(device)
inputs = {k: v.to(device) for k, v in inputs.items()}

# 7. Save model
model.save_pretrained("./my_model")
tokenizer.save_pretrained("./my_model")

# Load saved model
loaded_model = AutoModel.from_pretrained("./my_model")
```

### Q32: How do you fine-tune a pretrained transformer?
**A:** Fine-tuning adapts pretrained models to specific tasks.

**Example**:
```python
from transformers import (
    AutoTokenizer,
    AutoModelForSequenceClassification,
    Trainer,
    TrainingArguments
)
from datasets import load_dataset
import torch
import numpy as np

# 1. Load pretrained model
model_name = "distilbert-base-uncased"
model = AutoModelForSequenceClassification.from_pretrained(
    model_name,
    num_labels=2  # Binary classification
)
tokenizer = AutoTokenizer.from_pretrained(model_name)

# 2. Prepare dataset
# Using dummy data for example
texts = ["I love this!", "This is terrible", "Great product", "Awful experience"]
labels = [1, 0, 1, 0]  # 1=positive, 0=negative

# Tokenize
def tokenize_function(examples):
    return tokenizer(
        examples["text"],
        padding="max_length",
        truncation=True,
        max_length=128
    )

from datasets import Dataset
dataset = Dataset.from_dict({"text": texts, "label": labels})
tokenized_dataset = dataset.map(tokenize_function, batched=True)

# 3. Define metrics
from sklearn.metrics import accuracy_score, precision_recall_fscore_support

def compute_metrics(pred):
    labels = pred.label_ids
    preds = pred.predictions.argmax(-1)
    precision, recall, f1, _ = precision_recall_fscore_support(labels, preds, average='binary')
    acc = accuracy_score(labels, preds)
    return {
        'accuracy': acc,
        'f1': f1,
        'precision': precision,
        'recall': recall
    }

# 4. Training arguments
training_args = TrainingArguments(
    output_dir="./results",
    num_train_epochs=3,
    per_device_train_batch_size=8,
    per_device_eval_batch_size=8,
    warmup_steps=100,
    weight_decay=0.01,
    logging_dir='./logs',
    logging_steps=10,
    evaluation_strategy="epoch",
    save_strategy="epoch",
    load_best_model_at_end=True,
)

# 5. Initialize trainer
trainer = Trainer(
    model=model,
    args=training_args,
    train_dataset=tokenized_dataset,
    eval_dataset=tokenized_dataset,  # Use separate eval set in practice
    compute_metrics=compute_metrics,
)

# 6. Train
# trainer.train()

# 7. Evaluate
# results = trainer.evaluate()
# print(results)

# 8. Make predictions
test_texts = ["This is amazing!", "Really bad"]
test_inputs = tokenizer(test_texts, return_tensors="pt", padding=True, truncation=True)

model.eval()
with torch.no_grad():
    outputs = model(**test_inputs)
    predictions = torch.argmax(outputs.logits, dim=1)

for text, pred in zip(test_texts, predictions):
    print(f"Text: '{text}' -> Sentiment: {'Positive' if pred == 1 else 'Negative'}")

# 9. Save fine-tuned model
model.save_pretrained("./fine_tuned_model")
tokenizer.save_pretrained("./fine_tuned_model")
```

### Q33: How do you implement text generation with transformers?
**A:** Use generate() method with various strategies.

**Example**:
```python
from transformers import AutoTokenizer, AutoModelForCausalLM
import torch

# Load model
model_name = "gpt2"
tokenizer = AutoTokenizer.from_pretrained(model_name)
model = AutoModelForCausalLM.from_pretrained(model_name)

prompt = "Once upon a time"
inputs = tokenizer(prompt, return_tensors="pt")

# 1. Greedy search (default)
outputs = model.generate(
    inputs['input_ids'],
    max_length=50,
    pad_token_id=tokenizer.eos_token_id
)
print("Greedy:")
print(tokenizer.decode(outputs[0], skip_special_tokens=True))

# 2. Beam search
outputs = model.generate(
    inputs['input_ids'],
    max_length=50,
    num_beams=5,
    early_stopping=True,
    pad_token_id=tokenizer.eos_token_id
)
print("\nBeam search:")
print(tokenizer.decode(outputs[0], skip_special_tokens=True))

# 3. Sampling with temperature
outputs = model.generate(
    inputs['input_ids'],
    max_length=50,
    do_sample=True,
    temperature=0.7,  # Higher = more random
    pad_token_id=tokenizer.eos_token_id
)
print("\nSampling:")
print(tokenizer.decode(outputs[0], skip_special_tokens=True))

# 4. Top-k sampling
outputs = model.generate(
    inputs['input_ids'],
    max_length=50,
    do_sample=True,
    top_k=50,  # Consider only top 50 tokens
    pad_token_id=tokenizer.eos_token_id
)
print("\nTop-k sampling:")
print(tokenizer.decode(outputs[0], skip_special_tokens=True))

# 5. Top-p (nucleus) sampling
outputs = model.generate(
    inputs['input_ids'],
    max_length=50,
    do_sample=True,
    top_p=0.9,  # Consider tokens with cumulative probability 0.9
    pad_token_id=tokenizer.eos_token_id
)
print("\nTop-p sampling:")
print(tokenizer.decode(outputs[0], skip_special_tokens=True))

# 6. Combined: Top-k + Top-p + Temperature
outputs = model.generate(
    inputs['input_ids'],
    max_length=50,
    do_sample=True,
    temperature=0.8,
    top_k=50,
    top_p=0.95,
    repetition_penalty=1.2,  # Penalize repetition
    pad_token_id=tokenizer.eos_token_id
)
print("\nCombined:")
print(tokenizer.decode(outputs[0], skip_special_tokens=True))

# 7. Generate multiple sequences
outputs = model.generate(
    inputs['input_ids'],
    max_length=30,
    num_return_sequences=3,  # Generate 3 different continuations
    do_sample=True,
    temperature=0.9,
    pad_token_id=tokenizer.eos_token_id
)

print("\nMultiple sequences:")
for i, output in enumerate(outputs):
    print(f"{i+1}. {tokenizer.decode(output, skip_special_tokens=True)}")

# 8. With stopping criteria
from transformers import StoppingCriteria, StoppingCriteriaList

class StopOnToken(StoppingCriteria):
    def __init__(self, stop_token_id):
        self.stop_token_id = stop_token_id

    def __call__(self, input_ids, scores, **kwargs):
        return self.stop_token_id in input_ids[0]

stop_token = tokenizer.encode(".")[0]
stopping_criteria = StoppingCriteriaList([StopOnToken(stop_token)])

outputs = model.generate(
    inputs['input_ids'],
    max_length=100,
    stopping_criteria=stopping_criteria,
    pad_token_id=tokenizer.eos_token_id
)
print("\nWith stopping:")
print(tokenizer.decode(outputs[0], skip_special_tokens=True))
```

### Q34: How do you use LoRA for efficient fine-tuning?
**A:** LoRA adds trainable low-rank matrices to freeze pretrained models.

**Example**:
```python
from transformers import AutoModelForCausalLM, AutoTokenizer, TrainingArguments, Trainer
from peft import LoraConfig, get_peft_model, TaskType
import torch

# 1. Load base model
model_name = "gpt2"
model = AutoModelForCausalLM.from_pretrained(model_name)
tokenizer = AutoTokenizer.from_pretrained(model_name)
tokenizer.pad_token = tokenizer.eos_token

# 2. Configure LoRA
lora_config = LoraConfig(
    task_type=TaskType.CAUSAL_LM,
    r=8,  # Rank
    lora_alpha=32,  # Scaling factor
    lora_dropout=0.1,
    target_modules=["c_attn"],  # Which modules to add LoRA to
)

# 3. Apply LoRA to model
model = get_peft_model(model, lora_config)

# Check trainable parameters
model.print_trainable_parameters()
# Output: trainable params: XXX || all params: YYY || trainable%: Z.ZZ

# 4. Prepare dummy dataset
texts = ["Hello world", "How are you", "I am fine", "Thank you"]
dataset = [{"text": t} for t in texts]

from datasets import Dataset
dataset = Dataset.from_list(dataset)

def tokenize(examples):
    return tokenizer(examples["text"], padding="max_length", truncation=True, max_length=32)

tokenized_dataset = dataset.map(tokenize, batched=True)

# 5. Training arguments
training_args = TrainingArguments(
    output_dir="./lora_model",
    num_train_epochs=3,
    per_device_train_batch_size=2,
    learning_rate=3e-4,  # Higher LR for LoRA
    logging_steps=10,
)

# 6. Train
trainer = Trainer(
    model=model,
    args=training_args,
    train_dataset=tokenized_dataset,
)

# trainer.train()

# 7. Save LoRA weights (much smaller than full model)
model.save_pretrained("./lora_weights")

# 8. Load LoRA weights
from peft import PeftModel

base_model = AutoModelForCausalLM.from_pretrained(model_name)
lora_model = PeftModel.from_pretrained(base_model, "./lora_weights")

# 9. Merge LoRA weights into base model (optional)
merged_model = lora_model.merge_and_unload()
merged_model.save_pretrained("./merged_model")

# 10. Compare sizes
import os

def get_size(path):
    total = 0
    for dirpath, dirnames, filenames in os.walk(path):
        for f in filenames:
            fp = os.path.join(dirpath, f)
            total += os.path.getsize(fp)
    return total / 1e6  # MB

# print(f"LoRA weights: {get_size('./lora_weights'):.2f} MB")
# print(f"Full model: {get_size('./merged_model'):.2f} MB")
```

**Benefits**:
- Train only 0.1-1% of parameters
- Much faster training
- Lower memory requirements
- Multiple LoRA adapters can share one base model

### Q35: How do you implement attention visualization?
**A:** Visualize what the model is paying attention to.

**Example**:
```python
from transformers import AutoTokenizer, AutoModel
import torch
import matplotlib.pyplot as plt
import numpy as np

# Load model that outputs attentions
model_name = "bert-base-uncased"
tokenizer = AutoTokenizer.from_pretrained(model_name)
model = AutoModel.from_pretrained(model_name, output_attentions=True)

# Prepare text
text = "The cat sat on the mat"
inputs = tokenizer(text, return_tensors="pt")
tokens = tokenizer.convert_ids_to_tokens(inputs['input_ids'][0])

# Forward pass
outputs = model(**inputs)

# Get attention weights
# Shape: (batch, num_heads, seq_len, seq_len)
attentions = outputs.attentions  # Tuple of attention from each layer

# Visualize attention from last layer
last_layer_attention = attentions[-1][0]  # Remove batch dimension
print(f"Attention shape: {last_layer_attention.shape}")  # [num_heads, seq_len, seq_len]

# Average attention across all heads
avg_attention = last_layer_attention.mean(dim=0).detach().numpy()

# Plot heatmap
def plot_attention(attention, tokens):
    fig, ax = plt.subplots(figsize=(10, 8))

    im = ax.imshow(attention, cmap='viridis')

    # Set ticks
    ax.set_xticks(range(len(tokens)))
    ax.set_yticks(range(len(tokens)))
    ax.set_xticklabels(tokens, rotation=90)
    ax.set_yticklabels(tokens)

    # Add colorbar
    plt.colorbar(im, ax=ax)

    plt.title("Attention Weights")
    plt.xlabel("Key (attended to)")
    plt.ylabel("Query (attending from)")
    plt.tight_layout()
    # plt.show()

plot_attention(avg_attention, tokens)

# Visualize specific head
def plot_head_attention(attention, head_idx, tokens):
    head_attention = attention[head_idx].detach().numpy()
    plot_attention(head_attention, tokens)

plot_head_attention(last_layer_attention, head_idx=0, tokens=tokens)

# Attention flow across layers
def plot_attention_across_layers(attentions, tokens):
    num_layers = len(attentions)

    fig, axes = plt.subplots(1, min(num_layers, 4), figsize=(20, 5))

    layer_indices = [0, num_layers//3, 2*num_layers//3, num_layers-1]

    for idx, layer_idx in enumerate(layer_indices):
        if layer_idx < num_layers:
            attention = attentions[layer_idx][0].mean(dim=0).detach().numpy()

            axes[idx].imshow(attention, cmap='viridis')
            axes[idx].set_title(f"Layer {layer_idx}")
            axes[idx].set_xticks(range(len(tokens)))
            axes[idx].set_yticks(range(len(tokens)))
            axes[idx].set_xticklabels(tokens, rotation=90, fontsize=8)
            axes[idx].set_yticklabels(tokens, fontsize=8)

    plt.tight_layout()
    # plt.show()

plot_attention_across_layers(attentions, tokens)

# Find which tokens attend most to a specific token
def get_top_attending_tokens(attention, token_idx, tokens, top_k=3):
    """Find which tokens attend most to token_idx"""
    attending_weights = attention[:, token_idx]  # All tokens attending to token_idx
    top_indices = attending_weights.argsort()[-top_k:][::-1]

    print(f"\nTop tokens attending to '{tokens[token_idx]}':")
    for idx in top_indices:
        print(f"  {tokens[idx]}: {attending_weights[idx]:.4f}")

get_top_attending_tokens(avg_attention, token_idx=3, tokens=tokens)
```

### Q36: How do you use Flash Attention for efficiency?
**A:** Flash Attention speeds up attention computation.

**Example**:
```python
# Flash Attention requires specific installation
# pip install flash-attn --no-build-isolation

import torch
import torch.nn as nn

# Using Flash Attention in custom model
try:
    from flash_attn import flash_attn_func
    FLASH_AVAILABLE = True
except ImportError:
    FLASH_AVAILABLE = False
    print("Flash Attention not available. Install with: pip install flash-attn")

class FlashAttentionLayer(nn.Module):
    def __init__(self, d_model, n_heads):
        super().__init__()
        self.d_model = d_model
        self.n_heads = n_heads
        self.head_dim = d_model // n_heads

        self.qkv = nn.Linear(d_model, 3 * d_model)
        self.out = nn.Linear(d_model, d_model)

    def forward(self, x):
        batch_size, seq_len, d_model = x.shape

        # Get Q, K, V
        qkv = self.qkv(x)
        qkv = qkv.reshape(batch_size, seq_len, 3, self.n_heads, self.head_dim)
        q, k, v = qkv.unbind(dim=2)

        if FLASH_AVAILABLE:
            # Use Flash Attention
            attn_output = flash_attn_func(q, k, v, dropout_p=0.0, causal=False)
        else:
            # Fallback to standard attention
            attn_output = self.standard_attention(q, k, v)

        # Reshape and project
        attn_output = attn_output.reshape(batch_size, seq_len, d_model)
        output = self.out(attn_output)

        return output

    def standard_attention(self, q, k, v):
        """Standard attention as fallback"""
        batch_size, seq_len, n_heads, head_dim = q.shape

        # Transpose for attention computation
        q = q.transpose(1, 2)  # [batch, heads, seq, head_dim]
        k = k.transpose(1, 2)
        v = v.transpose(1, 2)

        # Attention scores
        scores = torch.matmul(q, k.transpose(-2, -1)) / (head_dim ** 0.5)
        attn = torch.softmax(scores, dim=-1)

        # Apply attention to values
        out = torch.matmul(attn, v)
        out = out.transpose(1, 2)  # Back to [batch, seq, heads, head_dim]

        return out

# Using Flash Attention with Hugging Face models
from transformers import AutoModelForCausalLM

model_name = "gpt2"

# Load with Flash Attention 2 (if available)
try:
    model = AutoModelForCausalLM.from_pretrained(
        model_name,
        use_flash_attention_2=True,  # Enable Flash Attention
        torch_dtype=torch.float16,
        device_map="auto"
    )
    print("Loaded with Flash Attention 2")
except Exception as e:
    model = AutoModelForCausalLM.from_pretrained(model_name)
    print(f"Loaded without Flash Attention: {e}")

# Test
x = torch.randn(2, 128, 768)  # [batch, seq_len, d_model]
flash_layer = FlashAttentionLayer(d_model=768, n_heads=12)

# Forward pass
output = flash_layer(x)
print(f"Output shape: {output.shape}")

# Compare speed (if Flash Attention available)
if FLASH_AVAILABLE:
    import time

    # Warmup
    for _ in range(10):
        _ = flash_layer(x)

    # Benchmark
    start = time.time()
    for _ in range(100):
        _ = flash_layer(x)
    flash_time = time.time() - start

    print(f"Flash Attention time: {flash_time:.4f}s for 100 iterations")
```

**Benefits**:
- 2-4x faster attention computation
- Lower memory usage
- Enables longer context lengths
- No accuracy loss (mathematically equivalent)

### Q37: How do you implement PEFT (Parameter-Efficient Fine-Tuning)?
**A:** PEFT methods fine-tune models efficiently.

**Example**:
```python
from transformers import AutoModelForCausalLM, AutoTokenizer
from peft import (
    get_peft_model,
    LoraConfig,
    PrefixTuningConfig,
    PromptTuningConfig,
    TaskType
)
import torch

model_name = "gpt2"
model = AutoModelForCausalLM.from_pretrained(model_name)
tokenizer = AutoTokenizer.from_pretrained(model_name)

# Method 1: LoRA (Low-Rank Adaptation)
lora_config = LoraConfig(
    task_type=TaskType.CAUSAL_LM,
    r=8,  # Rank
    lora_alpha=32,
    lora_dropout=0.1,
    target_modules=["c_attn", "c_proj"]
)
lora_model = get_peft_model(model, lora_config)
print("LoRA:")
lora_model.print_trainable_parameters()

# Method 2: Prefix Tuning
prefix_config = PrefixTuningConfig(
    task_type=TaskType.CAUSAL_LM,
    num_virtual_tokens=20,  # Number of prefix tokens
    prefix_projection=False
)
prefix_model = get_peft_model(model, prefix_config)
print("\nPrefix Tuning:")
prefix_model.print_trainable_parameters()

# Method 3: Prompt Tuning
prompt_config = PromptTuningConfig(
    task_type=TaskType.CAUSAL_LM,
    num_virtual_tokens=20,
    prompt_tuning_init="TEXT",
    prompt_tuning_init_text="Classify if the text is positive or negative:"
)
prompt_model = get_peft_model(model, prompt_config)
print("\nPrompt Tuning:")
prompt_model.print_trainable_parameters()

# Compare parameter counts
def count_parameters(model):
    total = sum(p.numel() for p in model.parameters())
    trainable = sum(p.numel() for p in model.parameters() if p.requires_grad)
    return total, trainable

base_total, base_trainable = count_parameters(model)
lora_total, lora_trainable = count_parameters(lora_model)

print(f"\nBase model: {base_total:,} total, {base_trainable:,} trainable")
print(f"LoRA model: {lora_total:,} total, {lora_trainable:,} trainable")
print(f"Trainable %: {100 * lora_trainable / lora_total:.2f}%")

# Training with PEFT model (example)
from transformers import TrainingArguments, Trainer

# Prepare dummy data
texts = ["positive example", "negative example"]
labels = [1, 0]

from datasets import Dataset
dataset = Dataset.from_dict({"text": texts, "label": labels})

def tokenize(examples):
    return tokenizer(
        examples["text"],
        padding="max_length",
        truncation=True,
        max_length=128
    )

tokenized = dataset.map(tokenize, batched=True)

training_args = TrainingArguments(
    output_dir="./peft_model",
    num_train_epochs=1,
    per_device_train_batch_size=1,
    learning_rate=3e-4
)

# trainer = Trainer(
#     model=lora_model,
#     args=training_args,
#     train_dataset=tokenized
# )
# trainer.train()

# Save only PEFT parameters (very small)
lora_model.save_pretrained("./lora_adapter")

# Load PEFT adapter
from peft import PeftModel

base = AutoModelForCausalLM.from_pretrained(model_name)
loaded_model = PeftModel.from_pretrained(base, "./lora_adapter")

# Generate with PEFT model
text = "Once upon a time"
inputs = tokenizer(text, return_tensors="pt")

with torch.no_grad():
    outputs = loaded_model.generate(**inputs, max_length=50)
generated = tokenizer.decode(outputs[0])
print(f"\nGenerated: {generated}")
```

### Q38: How do you implement gradient checkpointing for memory efficiency?
**A:** Trade compute for memory by recomputing activations during backward pass.

**Example**:
```python
import torch
import torch.nn as nn
from torch.utils.checkpoint import checkpoint

class LargeModel(nn.Module):
    def __init__(self, use_checkpointing=False):
        super().__init__()
        self.use_checkpointing = use_checkpointing

        # Many layers
        self.layers = nn.ModuleList([
            nn.Sequential(
                nn.Linear(1000, 1000),
                nn.ReLU(),
                nn.Dropout(0.1)
            ) for _ in range(10)
        ])

        self.output = nn.Linear(1000, 10)

    def forward(self, x):
        for layer in self.layers:
            if self.use_checkpointing:
                # Use gradient checkpointing
                x = checkpoint(layer, x)
            else:
                x = layer(x)

        return self.output(x)

# Compare memory usage
def measure_memory(model, x):
    if torch.cuda.is_available():
        torch.cuda.reset_peak_memory_stats()

        output = model(x)
        loss = output.sum()
        loss.backward()

        memory = torch.cuda.max_memory_allocated() / 1e9  # GB
        return memory
    else:
        return 0

if torch.cuda.is_available():
    device = torch.device('cuda')

    # Without checkpointing
    model_no_ckpt = LargeModel(use_checkpointing=False).to(device)
    x = torch.randn(32, 1000).to(device)
    memory_no_ckpt = measure_memory(model_no_ckpt, x)
    print(f"Memory without checkpointing: {memory_no_ckpt:.2f} GB")

    # With checkpointing
    model_with_ckpt = LargeModel(use_checkpointing=True).to(device)
    x = torch.randn(32, 1000).to(device)
    memory_with_ckpt = measure_memory(model_with_ckpt, x)
    print(f"Memory with checkpointing: {memory_with_ckpt:.2f} GB")
    print(f"Memory saved: {memory_no_ckpt - memory_with_ckpt:.2f} GB")

# Using with Hugging Face models
from transformers import AutoModelForCausalLM

model = AutoModelForCausalLM.from_pretrained("gpt2")

# Enable gradient checkpointing
model.gradient_checkpointing_enable()

# Training will use less memory now
x = torch.randint(0, 50257, (2, 128))  # Token IDs

outputs = model(x, labels=x)
loss = outputs.loss
loss.backward()

print("Gradient checkpointing enabled for Hugging Face model")

# Disable if needed
model.gradient_checkpointing_disable()
```

**Trade-offs**:
- **Memory**: Reduced by ~50-70%
- **Speed**: Slower by ~20-30% (recomputing activations)
- **Use when**: GPU memory is the bottleneck

### Q39: How do you implement model parallelism?
**A:** Split model across multiple GPUs.

**Example**:
```python
import torch
import torch.nn as nn

class LargeModelWithParallelism(nn.Module):
    def __init__(self):
        super().__init__()

        # First half on GPU 0
        self.part1 = nn.Sequential(
            nn.Linear(1000, 2000),
            nn.ReLU(),
            nn.Linear(2000, 2000),
            nn.ReLU()
        )

        # Second half on GPU 1
        self.part2 = nn.Sequential(
            nn.Linear(2000, 1000),
            nn.ReLU(),
            nn.Linear(1000, 10)
        )

        # Move parts to different GPUs
        if torch.cuda.device_count() >= 2:
            self.part1 = self.part1.to('cuda:0')
            self.part2 = self.part2.to('cuda:1')
        else:
            self.part1 = self.part1.to('cuda' if torch.cuda.is_available() else 'cpu')
            self.part2 = self.part2.to('cuda' if torch.cuda.is_available() else 'cpu')

    def forward(self, x):
        # Process on first GPU
        x = self.part1(x)

        # Move to second GPU
        if torch.cuda.device_count() >= 2:
            x = x.to('cuda:1')

        # Process on second GPU
        x = self.part2(x)

        return x

# Using PyTorch's pipeline parallelism
from torch.distributed.pipeline.sync import Pipe

if torch.cuda.device_count() >= 2:
    # Create sequential model
    model = nn.Sequential(
        nn.Linear(1000, 2000),
        nn.ReLU(),
        nn.Linear(2000, 2000),
        nn.ReLU(),
        nn.Linear(2000, 1000),
        nn.ReLU(),
        nn.Linear(1000, 10)
    )

    # Wrap with Pipe (automatically splits across GPUs)
    model = Pipe(model, chunks=8)  # Process 8 micro-batches

    print("Model parallelism enabled across GPUs")

# Using Hugging Face's device_map
from transformers import AutoModelForCausalLM

model = AutoModelForCausalLM.from_pretrained(
    "gpt2",
    device_map="auto",  # Automatically distribute across available GPUs
    torch_dtype=torch.float16
)

print("\nModel distributed with device_map:")
print(model.hf_device_map)

# Manual device map
device_map = {
    'transformer.wte': 0,
    'transformer.wpe': 0,
    'transformer.h.0': 0,
    'transformer.h.1': 0,
    'transformer.h.2': 1,
    'transformer.h.3': 1,
    # ... rest of layers
}

# Load with custom device map
# model = AutoModelForCausalLM.from_pretrained(
#     "gpt2",
#     device_map=device_map
# )
```

### Q40: How do you use mixed training strategies (DDP, FSDP)?
**A:** Combine data parallelism with various strategies.

**Example**:
```python
import torch
import torch.nn as nn
from torch.nn.parallel import DistributedDataParallel as DDP
import torch.distributed as dist

# Basic DDP setup
def setup_ddp():
    """Initialize distributed training"""
    dist.init_process_group(backend='nccl')
    local_rank = int(os.environ['LOCAL_RANK'])
    torch.cuda.set_device(local_rank)
    return local_rank

# Example model
class MyModel(nn.Module):
    def __init__(self):
        super().__init__()
        self.fc1 = nn.Linear(1000, 500)
        self.fc2 = nn.Linear(500, 10)

    def forward(self, x):
        x = torch.relu(self.fc1(x))
        return self.fc2(x)

# DDP training script
"""
# Run with: torchrun --nproc_per_node=2 script.py

import os

if 'LOCAL_RANK' in os.environ:
    local_rank = setup_ddp()

    model = MyModel().to(local_rank)
    model = DDP(model, device_ids=[local_rank])

    # Training loop
    optimizer = torch.optim.Adam(model.parameters())

    for epoch in range(10):
        for batch in dataloader:
            inputs, labels = batch
            inputs = inputs.to(local_rank)
            labels = labels.to(local_rank)

            optimizer.zero_grad()
            outputs = model(inputs)
            loss = nn.CrossEntropyLoss()(outputs, labels)
            loss.backward()
            optimizer.step()

    dist.destroy_process_group()
"""

# Using PyTorch Lightning for easy distributed training
import pytorch_lightning as pl

class LitModel(pl.LightningModule):
    def __init__(self):
        super().__init__()
        self.model = MyModel()

    def forward(self, x):
        return self.model(x)

    def training_step(self, batch, batch_idx):
        x, y = batch
        y_hat = self(x)
        loss = nn.CrossEntropyLoss()(y_hat, y)
        return loss

    def configure_optimizers(self):
        return torch.optim.Adam(self.parameters())

# Train with DDP automatically
# trainer = pl.Trainer(
#     accelerator='gpu',
#     devices=2,  # Use 2 GPUs
#     strategy='ddp'  # Distributed Data Parallel
# )
# trainer.fit(model, dataloader)

# FSDP (Fully Sharded Data Parallel) for large models
from torch.distributed.fsdp import FullyShardedDataParallel as FSDP

"""
# FSDP example
if 'LOCAL_RANK' in os.environ:
    local_rank = setup_ddp()

    model = MyModel().to(local_rank)
    model = FSDP(model)  # Shard model across GPUs

    # Training loop same as DDP
"""

# Using with Hugging Face Trainer
from transformers import TrainingArguments

training_args = TrainingArguments(
    output_dir="./output",
    per_device_train_batch_size=8,
    # Distributed strategies
    # local_rank=-1,  # Set by torch.distributed.launch
    ddp_find_unused_parameters=False,
    # Or use FSDP
    # fsdp="full_shard auto_wrap",
    # fsdp_min_num_params=1e6,
)

print("Distributed training configured")
```

---

## Section 6: RAG, LangChain, and LangGraph with PyTorch (Q41-Q90)

### Q41: What is RAG and how does PyTorch fit in?
**A:** RAG (Retrieval-Augmented Generation) combines retrieval systems with LLMs. PyTorch powers the embedding models and LLMs used in RAG.

**Simple example**:
```python
import torch
from sentence_transformers import SentenceTransformer

# Load embedding model (PyTorch-based)
model = SentenceTransformer('all-MiniLM-L6-v2')

# Create embeddings
docs = ["Paris is in France", "Berlin is in Germany"]
embeddings = model.encode(docs, convert_to_tensor=True)

# Query
query = "Where is Paris?"
query_emb = model.encode(query, convert_to_tensor=True)

# Cosine similarity
scores = torch.nn.functional.cosine_similarity(query_emb, embeddings)
print(f"Scores: {scores}")  # [0.6234, 0.2341]
```

### Q42: How to create custom embeddings with PyTorch for RAG?
**A:** Build a simple embedding model using PyTorch's nn.Module.

**Simple example**:
```python
import torch
import torch.nn as nn

class SimpleEmbedder(nn.Module):
    def __init__(self, vocab_size, embed_dim):
        super().__init__()
        self.embedding = nn.Embedding(vocab_size, embed_dim)
        self.norm = nn.LayerNorm(embed_dim)

    def forward(self, x):
        emb = self.embedding(x)
        return self.norm(emb.mean(dim=1))  # Pool tokens

# Usage
model = SimpleEmbedder(vocab_size=10000, embed_dim=384)
tokens = torch.randint(0, 10000, (2, 20))  # 2 docs, 20 tokens
embeddings = model(tokens)
print(embeddings.shape)  # torch.Size([2, 384])
```

### Q43: How to integrate PyTorch models with LangChain?
**A:** Use LangChain's HuggingFacePipeline or custom LLM wrapper.

**Simple example**:
```python
from langchain.llms import HuggingFacePipeline
from transformers import AutoTokenizer, AutoModelForCausalLM, pipeline

# Load PyTorch model
model = AutoModelForCausalLM.from_pretrained("gpt2")
tokenizer = AutoTokenizer.from_pretrained("gpt2")

# Create pipeline
pipe = pipeline("text-generation", model=model, tokenizer=tokenizer, max_new_tokens=50)

# Wrap for LangChain
llm = HuggingFacePipeline(pipeline=pipe)

# Use in LangChain
response = llm("What is RAG?")
print(response)
```

### Q44: How to build a vector store with PyTorch embeddings?
**A:** Create embeddings with PyTorch and store them for similarity search.

**Simple example**:
```python
import torch
from sentence_transformers import SentenceTransformer

# Embedding model
model = SentenceTransformer('all-MiniLM-L6-v2')

# Document store
docs = ["RAG uses retrieval", "LangChain builds apps", "PyTorch is a framework"]
doc_embeddings = model.encode(docs, convert_to_tensor=True)

# Query
query = "What is RAG?"
query_emb = model.encode(query, convert_to_tensor=True)

# Find top-k similar
similarities = torch.mm(query_emb.unsqueeze(0), doc_embeddings.T)
top_k = torch.topk(similarities, k=2)

print(f"Top docs: {[docs[i] for i in top_k.indices[0]]}")
```

### Q45: How to use FAISS with PyTorch for efficient retrieval?
**A:** Combine FAISS for fast search with PyTorch embeddings.

**Simple example**:
```python
import torch
import faiss
import numpy as np
from sentence_transformers import SentenceTransformer

# Create embeddings
model = SentenceTransformer('all-MiniLM-L6-v2')
docs = ["Python is great", "PyTorch for ML", "RAG combines search and LLMs"]
embeddings = model.encode(docs, convert_to_tensor=True).cpu().numpy()

# Build FAISS index
dimension = embeddings.shape[1]
index = faiss.IndexFlatL2(dimension)
index.add(embeddings)

# Search
query = "machine learning"
query_emb = model.encode(query, convert_to_tensor=True).cpu().numpy()
distances, indices = index.search(query_emb.reshape(1, -1), k=2)

print(f"Top docs: {[docs[i] for i in indices[0]]}")
```

### Q46: How to create a custom retriever with PyTorch?
**A:** Build a retriever class that uses PyTorch models for embedding.

**Simple example**:
```python
import torch
from sentence_transformers import SentenceTransformer

class PyTorchRetriever:
    def __init__(self, documents):
        self.model = SentenceTransformer('all-MiniLM-L6-v2')
        self.docs = documents
        self.doc_embs = self.model.encode(documents, convert_to_tensor=True)

    def retrieve(self, query, k=3):
        query_emb = self.model.encode(query, convert_to_tensor=True)
        scores = torch.mm(query_emb.unsqueeze(0), self.doc_embs.T)
        top_k = torch.topk(scores, k=min(k, len(self.docs)))
        return [self.docs[i] for i in top_k.indices[0]]

# Usage
retriever = PyTorchRetriever(["Doc 1", "Doc 2", "Doc 3"])
results = retriever.retrieve("query")
print(results)
```

### Q47: How to implement semantic chunking with PyTorch?
**A:** Use embeddings to chunk documents by semantic similarity.

**Simple example**:
```python
import torch
from sentence_transformers import SentenceTransformer

def semantic_chunk(text, model, threshold=0.5):
    sentences = text.split('. ')
    embeddings = model.encode(sentences, convert_to_tensor=True)

    chunks = []
    current_chunk = [sentences[0]]

    for i in range(1, len(sentences)):
        sim = torch.cosine_similarity(
            embeddings[i-1].unsqueeze(0),
            embeddings[i].unsqueeze(0)
        )
        if sim < threshold:
            chunks.append('. '.join(current_chunk))
            current_chunk = [sentences[i]]
        else:
            current_chunk.append(sentences[i])

    chunks.append('. '.join(current_chunk))
    return chunks

# Usage
model = SentenceTransformer('all-MiniLM-L6-v2')
text = "RAG is great. It uses retrieval. LangChain helps build apps. It's very useful."
chunks = semantic_chunk(text, model)
print(chunks)
```

### Q48: How to fine-tune embeddings for domain-specific RAG?
**A:** Fine-tune a PyTorch embedding model on your domain data.

**Simple example**:
```python
import torch
from sentence_transformers import SentenceTransformer, InputExample, losses
from torch.utils.data import DataLoader

# Load base model
model = SentenceTransformer('all-MiniLM-L6-v2')

# Training data: (text1, text2, similarity_score)
train_examples = [
    InputExample(texts=["RAG uses retrieval", "RAG retrieves documents"], label=0.9),
    InputExample(texts=["RAG uses retrieval", "Python is great"], label=0.1),
]

# DataLoader
train_dataloader = DataLoader(train_examples, shuffle=True, batch_size=2)

# Loss
train_loss = losses.CosineSimilarityLoss(model)

# Fine-tune
model.fit(
    train_objectives=[(train_dataloader, train_loss)],
    epochs=1,
    warmup_steps=10
)
print("Model fine-tuned")
```

### Q49: How to use LangChain's VectorStore with PyTorch embeddings?
**A:** Create custom embeddings and use with LangChain's vector stores.

**Simple example**:
```python
from langchain.embeddings import HuggingFaceEmbeddings
from langchain.vectorstores import Chroma
from langchain.schema import Document

# PyTorch-based embeddings
embeddings = HuggingFaceEmbeddings(model_name='all-MiniLM-L6-v2')

# Create documents
docs = [
    Document(page_content="RAG is powerful", metadata={"source": "doc1"}),
    Document(page_content="LangChain simplifies AI", metadata={"source": "doc2"})
]

# Create vector store
vectorstore = Chroma.from_documents(docs, embeddings)

# Query
results = vectorstore.similarity_search("What is RAG?", k=1)
print(results[0].page_content)
```

### Q50: How to implement re-ranking with PyTorch?
**A:** Use a cross-encoder model to re-rank retrieved documents.

**Simple example**:
```python
from sentence_transformers import CrossEncoder

# Load re-ranker
model = CrossEncoder('cross-encoder/ms-marco-MiniLM-L-6-v2')

# Retrieved docs
query = "What is RAG?"
docs = ["RAG uses retrieval", "Python is great", "RAG augments generation"]

# Score pairs
pairs = [[query, doc] for doc in docs]
scores = model.predict(pairs)

# Re-rank
ranked = sorted(zip(docs, scores), key=lambda x: x[1], reverse=True)
print(f"Top doc: {ranked[0][0]}")
```

### Q51: How to create a LangChain chain with PyTorch models?
**A:** Combine PyTorch models in a LangChain chain.

**Simple example**:
```python
from langchain.chains import RetrievalQA
from langchain.llms import HuggingFacePipeline
from langchain.embeddings import HuggingFaceEmbeddings
from langchain.vectorstores import Chroma
from transformers import pipeline

# Embeddings
embeddings = HuggingFaceEmbeddings(model_name='all-MiniLM-L6-v2')

# Vector store (mock)
vectorstore = Chroma.from_texts(
    ["RAG uses retrieval", "LangChain builds apps"],
    embeddings
)

# LLM
llm = HuggingFacePipeline(pipeline=pipeline("text-generation", model="gpt2", max_new_tokens=50))

# Chain
qa_chain = RetrievalQA.from_chain_type(
    llm=llm,
    chain_type="stuff",
    retriever=vectorstore.as_retriever()
)

# Run
result = qa_chain.run("What is RAG?")
print(result)
```

### Q52: How to implement hybrid search (dense + sparse) with PyTorch?
**A:** Combine dense embeddings and sparse retrieval like BM25.

**Simple example**:
```python
import torch
from sentence_transformers import SentenceTransformer
from rank_bm25 import BM25Okapi

# Documents
docs = ["RAG uses retrieval", "LangChain for apps", "PyTorch framework"]

# Dense retrieval
model = SentenceTransformer('all-MiniLM-L6-v2')
dense_embs = model.encode(docs, convert_to_tensor=True)

# Sparse retrieval
tokenized_docs = [doc.split() for doc in docs]
bm25 = BM25Okapi(tokenized_docs)

# Query
query = "What is RAG?"
query_emb = model.encode(query, convert_to_tensor=True)

# Dense scores
dense_scores = torch.mm(query_emb.unsqueeze(0), dense_embs.T)[0]

# Sparse scores
sparse_scores = torch.tensor(bm25.get_scores(query.split()))

# Combine (weighted)
final_scores = 0.7 * dense_scores + 0.3 * sparse_scores
top_idx = torch.argmax(final_scores)
print(f"Top doc: {docs[top_idx]}")
```

### Q53: How to use LangGraph for multi-step RAG workflows?
**A:** LangGraph creates state machines for complex RAG pipelines.

**Simple example**:
```python
from langgraph.graph import Graph, END

# Define workflow
workflow = Graph()

# Nodes
def retrieve(state):
    state['docs'] = ["Retrieved doc 1", "Retrieved doc 2"]
    return state

def rerank(state):
    state['docs'] = [state['docs'][0]]  # Keep top
    return state

def generate(state):
    state['answer'] = f"Answer based on: {state['docs'][0]}"
    return state

# Build graph
workflow.add_node("retrieve", retrieve)
workflow.add_node("rerank", rerank)
workflow.add_node("generate", generate)

workflow.add_edge("retrieve", "rerank")
workflow.add_edge("rerank", "generate")
workflow.add_edge("generate", END)

workflow.set_entry_point("retrieve")

# Compile and run
app = workflow.compile()
result = app.invoke({"query": "What is RAG?"})
print(result['answer'])
```

### Q54: How to implement conditional routing in RAG with LangGraph?
**A:** Use LangGraph to route queries based on classification.

**Simple example**:
```python
from langgraph.graph import Graph, END

def classify_query(state):
    # Simple classification (can use PyTorch model)
    query = state['query']
    if 'technical' in query.lower():
        state['type'] = 'technical'
    else:
        state['type'] = 'general'
    return state

def technical_retrieval(state):
    state['docs'] = ["Technical doc"]
    return state

def general_retrieval(state):
    state['docs'] = ["General doc"]
    return state

# Router function
def route(state):
    if state['type'] == 'technical':
        return "technical"
    return "general"

# Build graph
workflow = Graph()
workflow.add_node("classify", classify_query)
workflow.add_node("technical", technical_retrieval)
workflow.add_node("general", general_retrieval)

workflow.add_conditional_edges("classify", route, {
    "technical": "technical",
    "general": "general"
})
workflow.add_edge("technical", END)
workflow.add_edge("general", END)

workflow.set_entry_point("classify")

app = workflow.compile()
result = app.invoke({"query": "technical question"})
print(result)
```

### Q55: How to cache embeddings to optimize RAG performance?
**A:** Store computed embeddings to avoid recomputation.

**Simple example**:
```python
import torch
from sentence_transformers import SentenceTransformer
import pickle

class CachedEmbedder:
    def __init__(self, model_name):
        self.model = SentenceTransformer(model_name)
        self.cache = {}

    def encode(self, text):
        if text not in self.cache:
            self.cache[text] = self.model.encode(text, convert_to_tensor=True)
        return self.cache[text]

    def save_cache(self, path):
        with open(path, 'wb') as f:
            pickle.dump(self.cache, f)

    def load_cache(self, path):
        with open(path, 'rb') as f:
            self.cache = pickle.load(f)

# Usage
embedder = CachedEmbedder('all-MiniLM-L6-v2')
emb1 = embedder.encode("RAG is great")  # Computed
emb2 = embedder.encode("RAG is great")  # From cache
print(f"Cache hit: {torch.equal(emb1, emb2)}")
```

### Q56: How to implement query expansion with PyTorch?
**A:** Generate similar queries to improve retrieval recall.

**Simple example**:
```python
import torch
from transformers import AutoTokenizer, AutoModelForSeq2SeqLM

# Load model
tokenizer = AutoTokenizer.from_pretrained("t5-small")
model = AutoModelForSeq2SeqLM.from_pretrained("t5-small")

def expand_query(query, num_expansions=2):
    # Paraphrase query
    input_text = f"paraphrase: {query}"
    inputs = tokenizer(input_text, return_tensors="pt", max_length=512, truncation=True)

    outputs = model.generate(
        **inputs,
        max_length=50,
        num_return_sequences=num_expansions,
        num_beams=num_expansions + 1
    )

    expansions = [tokenizer.decode(out, skip_special_tokens=True) for out in outputs]
    return [query] + expansions

# Usage
expanded = expand_query("What is RAG?")
print(f"Expanded queries: {expanded}")
```

### Q57: How to monitor RAG pipeline performance with PyTorch metrics?
**A:** Track retrieval and generation metrics.

**Simple example**:
```python
import torch
from sentence_transformers import SentenceTransformer

class RAGMetrics:
    def __init__(self):
        self.model = SentenceTransformer('all-MiniLM-L6-v2')

    def retrieval_precision_at_k(self, query, retrieved_docs, relevant_docs, k=3):
        retrieved_k = retrieved_docs[:k]
        relevant_set = set(relevant_docs)
        hits = sum(1 for doc in retrieved_k if doc in relevant_set)
        return hits / k

    def answer_relevance(self, query, answer):
        query_emb = self.model.encode(query, convert_to_tensor=True)
        answer_emb = self.model.encode(answer, convert_to_tensor=True)
        similarity = torch.cosine_similarity(query_emb, answer_emb, dim=0)
        return similarity.item()

# Usage
metrics = RAGMetrics()
precision = metrics.retrieval_precision_at_k(
    "What is RAG?",
    ["RAG doc", "Other doc", "Another"],
    ["RAG doc"],
    k=3
)
print(f"Precision@3: {precision}")
```

### Q58: How to implement document filtering before retrieval?
**A:** Use PyTorch models to filter documents by relevance.

**Simple example**:
```python
import torch
from sentence_transformers import CrossEncoder

class DocumentFilter:
    def __init__(self, threshold=0.3):
        self.model = CrossEncoder('cross-encoder/ms-marco-MiniLM-L-6-v2')
        self.threshold = threshold

    def filter_docs(self, query, documents):
        pairs = [[query, doc] for doc in documents]
        scores = self.model.predict(pairs)

        filtered = [
            doc for doc, score in zip(documents, scores)
            if score > self.threshold
        ]
        return filtered

# Usage
filter_model = DocumentFilter(threshold=0.5)
docs = ["RAG uses retrieval", "Unrelated text", "RAG augments LLMs"]
filtered = filter_model.filter_docs("What is RAG?", docs)
print(f"Filtered docs: {filtered}")
```

### Q59: How to create multi-vector retrievals with PyTorch?
**A:** Generate multiple embeddings per document for better retrieval.

**Simple example**:
```python
import torch
from sentence_transformers import SentenceTransformer

class MultiVectorRetriever:
    def __init__(self):
        self.model = SentenceTransformer('all-MiniLM-L6-v2')

    def index_document(self, doc):
        # Split into sentences
        sentences = doc.split('. ')
        # Embed each sentence
        embeddings = self.model.encode(sentences, convert_to_tensor=True)
        return embeddings

    def retrieve(self, query, doc_embeddings):
        query_emb = self.model.encode(query, convert_to_tensor=True)
        # Max similarity across all vectors
        max_sim = torch.max(
            torch.mm(query_emb.unsqueeze(0), doc_embeddings.T)
        )
        return max_sim.item()

# Usage
retriever = MultiVectorRetriever()
doc = "RAG is great. It uses retrieval. LLMs generate answers."
doc_embs = retriever.index_document(doc)
score = retriever.retrieve("What is RAG?", doc_embs)
print(f"Score: {score}")
```

### Q60: How to implement contextual compression in RAG?
**A:** Use PyTorch models to extract relevant portions from retrieved docs.

**Simple example**:
```python
from transformers import AutoTokenizer, AutoModelForQuestionAnswering
import torch

class ContextualCompressor:
    def __init__(self):
        self.tokenizer = AutoTokenizer.from_pretrained("distilbert-base-uncased-distilled-squad")
        self.model = AutoModelForQuestionAnswering.from_pretrained("distilbert-base-uncased-distilled-squad")

    def compress(self, query, document, max_length=100):
        inputs = self.tokenizer(query, document, return_tensors="pt", truncation=True)

        with torch.no_grad():
            outputs = self.model(**inputs)

        start = torch.argmax(outputs.start_logits)
        end = torch.argmax(outputs.end_logits) + 1

        answer_tokens = inputs['input_ids'][0][start:end]
        compressed = self.tokenizer.decode(answer_tokens)
        return compressed

# Usage
compressor = ContextualCompressor()
doc = "RAG stands for Retrieval-Augmented Generation. It combines search with LLMs."
compressed = compressor.compress("What is RAG?", doc)
print(f"Compressed: {compressed}")
```

### Q61: How to use LangChain agents with PyTorch models?
**A:** Create agents that use PyTorch-based tools.

**Simple example**:
```python
from langchain.agents import Tool, AgentExecutor, create_react_agent
from langchain.llms import HuggingFacePipeline
from transformers import pipeline
from sentence_transformers import SentenceTransformer

# PyTorch-based tool
model = SentenceTransformer('all-MiniLM-L6-v2')

def similarity_tool(input_text):
    texts = input_text.split("|")
    if len(texts) != 2:
        return "Format: text1|text2"
    embs = model.encode(texts, convert_to_tensor=True)
    sim = torch.nn.functional.cosine_similarity(embs[0], embs[1], dim=0)
    return f"Similarity: {sim.item():.3f}"

# Define tool
tools = [
    Tool(
        name="Similarity",
        func=similarity_tool,
        description="Calculate similarity between two texts. Input: text1|text2"
    )
]

# Note: Full agent setup requires prompt template and LLM
print("Agent tool created")
```

### Q62: How to batch process embeddings for large RAG datasets?
**A:** Use PyTorch DataLoader for efficient batch processing.

**Simple example**:
```python
import torch
from torch.utils.data import Dataset, DataLoader
from sentence_transformers import SentenceTransformer

class TextDataset(Dataset):
    def __init__(self, texts):
        self.texts = texts

    def __len__(self):
        return len(self.texts)

    def __getitem__(self, idx):
        return self.texts[idx]

# Large dataset
texts = [f"Document {i}" for i in range(1000)]
dataset = TextDataset(texts)
dataloader = DataLoader(dataset, batch_size=32, shuffle=False)

# Batch encode
model = SentenceTransformer('all-MiniLM-L6-v2')
all_embeddings = []

for batch in dataloader:
    embeddings = model.encode(batch, convert_to_tensor=True)
    all_embeddings.append(embeddings)

all_embeddings = torch.cat(all_embeddings, dim=0)
print(f"Embeddings shape: {all_embeddings.shape}")
```

### Q63: How to implement conversation memory in RAG with PyTorch?
**A:** Store and retrieve conversation history using embeddings.

**Simple example**:
```python
import torch
from sentence_transformers import SentenceTransformer

class ConversationMemory:
    def __init__(self):
        self.model = SentenceTransformer('all-MiniLM-L6-v2')
        self.history = []
        self.embeddings = []

    def add(self, query, response):
        self.history.append({"query": query, "response": response})
        emb = self.model.encode(query, convert_to_tensor=True)
        self.embeddings.append(emb)

    def retrieve_relevant(self, query, k=2):
        if not self.embeddings:
            return []

        query_emb = self.model.encode(query, convert_to_tensor=True)
        all_embs = torch.stack(self.embeddings)
        scores = torch.mm(query_emb.unsqueeze(0), all_embs.T)[0]
        top_k = torch.topk(scores, k=min(k, len(self.history)))

        return [self.history[i] for i in top_k.indices]

# Usage
memory = ConversationMemory()
memory.add("What is RAG?", "RAG is retrieval-augmented generation")
memory.add("How does it work?", "It retrieves docs then generates")

relevant = memory.retrieve_relevant("Tell me about RAG")
print(relevant)
```

### Q64: How to use ColBERT for late interaction retrieval?
**A:** ColBERT performs token-level matching for better retrieval.

**Simple example**:
```python
import torch
import torch.nn.functional as F
from transformers import AutoTokenizer, AutoModel

class SimpleColBERT:
    def __init__(self):
        self.tokenizer = AutoTokenizer.from_pretrained("bert-base-uncased")
        self.model = AutoModel.from_pretrained("bert-base-uncased")

    def encode(self, text):
        inputs = self.tokenizer(text, return_tensors="pt", padding=True, truncation=True)
        with torch.no_grad():
            outputs = self.model(**inputs)
        # Token embeddings
        return F.normalize(outputs.last_hidden_state[0], dim=1)

    def score(self, query, document):
        q_emb = self.encode(query)
        d_emb = self.encode(document)
        # MaxSim
        scores = torch.mm(q_emb, d_emb.T)
        return torch.max(scores, dim=1)[0].sum().item()

# Usage
colbert = SimpleColBERT()
score = colbert.score("What is RAG?", "RAG uses retrieval and generation")
print(f"ColBERT score: {score}")
```

### Q65: How to implement feedback loops in RAG systems?
**A:** Use user feedback to improve retrieval and generation.

**Simple example**:
```python
import torch
from sentence_transformers import SentenceTransformer

class FeedbackRAG:
    def __init__(self):
        self.model = SentenceTransformer('all-MiniLM-L6-v2')
        self.feedback = []  # (query, doc, rating)

    def add_feedback(self, query, doc, rating):
        self.feedback.append({
            'query': query,
            'doc': doc,
            'rating': rating,
            'query_emb': self.model.encode(query, convert_to_tensor=True),
            'doc_emb': self.model.encode(doc, convert_to_tensor=True)
        })

    def adjust_score(self, query, doc, base_score):
        query_emb = self.model.encode(query, convert_to_tensor=True)
        doc_emb = self.model.encode(doc, convert_to_tensor=True)

        # Find similar feedback
        adjustment = 0
        for fb in self.feedback:
            q_sim = torch.cosine_similarity(query_emb, fb['query_emb'], dim=0)
            d_sim = torch.cosine_similarity(doc_emb, fb['doc_emb'], dim=0)
            if q_sim > 0.8 and d_sim > 0.8:
                adjustment += (fb['rating'] - 0.5) * 0.1

        return base_score + adjustment

# Usage
rag = FeedbackRAG()
rag.add_feedback("What is RAG?", "RAG doc", rating=1.0)
adjusted = rag.adjust_score("What is RAG?", "RAG doc", base_score=0.7)
print(f"Adjusted score: {adjusted}")
```

### Q66: How to implement query decomposition with PyTorch?
**A:** Break complex queries into sub-queries for better retrieval.

**Simple example**:
```python
from transformers import AutoTokenizer, AutoModelForSeq2SeqLM

class QueryDecomposer:
    def __init__(self):
        self.tokenizer = AutoTokenizer.from_pretrained("t5-small")
        self.model = AutoModelForSeq2SeqLM.from_pretrained("t5-small")

    def decompose(self, query):
        # Simple prompt-based decomposition
        prompt = f"break down this question into sub-questions: {query}"
        inputs = self.tokenizer(prompt, return_tensors="pt", max_length=512, truncation=True)

        outputs = self.model.generate(**inputs, max_length=100)
        decomposed = self.tokenizer.decode(outputs[0], skip_special_tokens=True)

        # Parse sub-questions (simplified)
        sub_queries = [q.strip() for q in decomposed.split(',')]
        return sub_queries

# Usage
decomposer = QueryDecomposer()
sub_queries = decomposer.decompose("What is RAG and how does it work?")
print(f"Sub-queries: {sub_queries}")
```

### Q67: How to use LangChain's LCEL with PyTorch models?
**A:** LangChain Expression Language (LCEL) chains PyTorch components.

**Simple example**:
```python
from langchain.schema.runnable import RunnableLambda
from sentence_transformers import SentenceTransformer
import torch

# PyTorch embedding function
model = SentenceTransformer('all-MiniLM-L6-v2')

def embed_text(text):
    return model.encode(text, convert_to_tensor=True)

def find_similar(embedding):
    # Mock document store
    docs = ["RAG uses retrieval", "LangChain builds apps"]
    doc_embs = model.encode(docs, convert_to_tensor=True)
    scores = torch.mm(embedding.unsqueeze(0), doc_embs.T)
    top_idx = torch.argmax(scores)
    return docs[top_idx]

# Create LCEL chain
embed_runnable = RunnableLambda(embed_text)
retrieve_runnable = RunnableLambda(find_similar)

chain = embed_runnable | retrieve_runnable

# Run
result = chain.invoke("What is RAG?")
print(f"Retrieved: {result}")
```

### Q68: How to implement cross-lingual RAG with PyTorch?
**A:** Use multilingual embeddings for cross-language retrieval.

**Simple example**:
```python
from sentence_transformers import SentenceTransformer
import torch

# Multilingual model
model = SentenceTransformer('paraphrase-multilingual-MiniLM-L12-v2')

# Documents in different languages
docs = [
    "RAG uses retrieval",  # English
    "RAG utilise la récupération",  # French
    "RAG verwendet Abruf"  # German
]

# Embed all
doc_embs = model.encode(docs, convert_to_tensor=True)

# Query in English
query = "What uses retrieval?"
query_emb = model.encode(query, convert_to_tensor=True)

# Find similar across languages
scores = torch.mm(query_emb.unsqueeze(0), doc_embs.T)
top_idx = torch.argmax(scores)

print(f"Top match: {docs[top_idx]}")
```

### Q69: How to implement active learning for RAG improvement?
**A:** Select uncertain examples for human annotation.

**Simple example**:
```python
import torch
from sentence_transformers import SentenceTransformer

class ActiveRAG:
    def __init__(self):
        self.model = SentenceTransformer('all-MiniLM-L6-v2')

    def uncertainty_score(self, query, documents):
        query_emb = self.model.encode(query, convert_to_tensor=True)
        doc_embs = self.model.encode(documents, convert_to_tensor=True)

        scores = torch.mm(query_emb.unsqueeze(0), doc_embs.T)[0]

        # Uncertainty: entropy or margin
        probs = torch.softmax(scores, dim=0)
        entropy = -torch.sum(probs * torch.log(probs + 1e-10))

        return entropy.item()

    def select_for_annotation(self, queries, documents, k=5):
        uncertainties = [
            (q, self.uncertainty_score(q, documents))
            for q in queries
        ]
        uncertainties.sort(key=lambda x: x[1], reverse=True)
        return [q for q, _ in uncertainties[:k]]

# Usage
active_rag = ActiveRAG()
queries = ["What is RAG?", "How does it work?", "Tell me about AI"]
docs = ["RAG doc", "AI doc", "Other doc"]
to_annotate = active_rag.select_for_annotation(queries, docs, k=2)
print(f"Annotate: {to_annotate}")
```

### Q70: How to implement streaming RAG responses?
**A:** Generate answers incrementally while retrieving.

**Simple example**:
```python
from transformers import AutoTokenizer, AutoModelForCausalLM
import torch

class StreamingRAG:
    def __init__(self):
        self.tokenizer = AutoTokenizer.from_pretrained("gpt2")
        self.model = AutoModelForCausalLM.from_pretrained("gpt2")

    def stream_generate(self, context, max_tokens=50):
        prompt = f"Context: {context}\nAnswer:"
        inputs = self.tokenizer(prompt, return_tensors="pt")

        generated = inputs['input_ids']

        for _ in range(max_tokens):
            with torch.no_grad():
                outputs = self.model(generated)

            next_token = torch.argmax(outputs.logits[:, -1, :], dim=-1)
            generated = torch.cat([generated, next_token.unsqueeze(0)], dim=1)

            # Yield token
            token_text = self.tokenizer.decode(next_token)
            yield token_text

            if next_token == self.tokenizer.eos_token_id:
                break

# Usage
rag = StreamingRAG()
context = "RAG combines retrieval with generation"
print("Streaming: ", end="")
for token in rag.stream_generate(context, max_tokens=20):
    print(token, end="", flush=True)
print()
```

### Q71: How to use LangGraph for self-correcting RAG?
**A:** Build a graph that validates and corrects answers.

**Simple example**:
```python
from langgraph.graph import Graph, END

def retrieve(state):
    state['docs'] = ["RAG uses retrieval"]
    return state

def generate(state):
    state['answer'] = "RAG retrieves documents"
    return state

def validate(state):
    # Simple validation
    if 'retrieval' in state['answer'].lower():
        state['valid'] = True
    else:
        state['valid'] = False
    return state

def correct(state):
    state['answer'] = "Corrected: " + state['answer']
    return state

def route_after_validate(state):
    return "end" if state['valid'] else "correct"

# Build graph
workflow = Graph()
workflow.add_node("retrieve", retrieve)
workflow.add_node("generate", generate)
workflow.add_node("validate", validate)
workflow.add_node("correct", correct)

workflow.add_edge("retrieve", "generate")
workflow.add_edge("generate", "validate")
workflow.add_conditional_edges("validate", route_after_validate, {
    "end": END,
    "correct": "correct"
})
workflow.add_edge("correct", END)

workflow.set_entry_point("retrieve")

app = workflow.compile()
result = app.invoke({"query": "What is RAG?"})
print(result)
```

### Q72: How to implement document versioning in RAG?
**A:** Track and retrieve from different document versions.

**Simple example**:
```python
import torch
from sentence_transformers import SentenceTransformer
from datetime import datetime

class VersionedDocStore:
    def __init__(self):
        self.model = SentenceTransformer('all-MiniLM-L6-v2')
        self.documents = []  # (text, embedding, version, timestamp)

    def add_version(self, text, version):
        emb = self.model.encode(text, convert_to_tensor=True)
        self.documents.append({
            'text': text,
            'embedding': emb,
            'version': version,
            'timestamp': datetime.now()
        })

    def retrieve(self, query, version=None):
        query_emb = self.model.encode(query, convert_to_tensor=True)

        # Filter by version
        candidates = [
            d for d in self.documents
            if version is None or d['version'] == version
        ]

        if not candidates:
            return None

        # Find best match
        embs = torch.stack([d['embedding'] for d in candidates])
        scores = torch.mm(query_emb.unsqueeze(0), embs.T)[0]
        best_idx = torch.argmax(scores)

        return candidates[best_idx]

# Usage
store = VersionedDocStore()
store.add_version("RAG v1 definition", version=1)
store.add_version("RAG v2 improved definition", version=2)

result = store.retrieve("What is RAG?", version=2)
print(f"Result: {result['text']}")
```

### Q73: How to implement token-aware chunking for RAG?
**A:** Chunk documents based on token limits for embeddings.

**Simple example**:
```python
from transformers import AutoTokenizer

class TokenAwareChunker:
    def __init__(self, max_tokens=512):
        self.tokenizer = AutoTokenizer.from_pretrained("bert-base-uncased")
        self.max_tokens = max_tokens

    def chunk(self, text):
        sentences = text.split('. ')
        chunks = []
        current_chunk = []
        current_length = 0

        for sentence in sentences:
            tokens = self.tokenizer.encode(sentence, add_special_tokens=False)
            token_count = len(tokens)

            if current_length + token_count > self.max_tokens:
                if current_chunk:
                    chunks.append('. '.join(current_chunk))
                current_chunk = [sentence]
                current_length = token_count
            else:
                current_chunk.append(sentence)
                current_length += token_count

        if current_chunk:
            chunks.append('. '.join(current_chunk))

        return chunks

# Usage
chunker = TokenAwareChunker(max_tokens=50)
text = "RAG is great. " * 100  # Long text
chunks = chunker.chunk(text)
print(f"Created {len(chunks)} chunks")
```

### Q74: How to use ensemble retrieval with PyTorch?
**A:** Combine multiple retrieval models for better results.

**Simple example**:
```python
import torch
from sentence_transformers import SentenceTransformer

class EnsembleRetriever:
    def __init__(self):
        self.models = [
            SentenceTransformer('all-MiniLM-L6-v2'),
            SentenceTransformer('paraphrase-MiniLM-L3-v2')
        ]

    def retrieve(self, query, documents, k=2):
        all_scores = []

        for model in self.models:
            query_emb = model.encode(query, convert_to_tensor=True)
            doc_embs = model.encode(documents, convert_to_tensor=True)
            scores = torch.mm(query_emb.unsqueeze(0), doc_embs.T)[0]
            all_scores.append(scores)

        # Average scores
        ensemble_scores = torch.stack(all_scores).mean(dim=0)
        top_k = torch.topk(ensemble_scores, k=k)

        return [documents[i] for i in top_k.indices]

# Usage
retriever = EnsembleRetriever()
docs = ["RAG uses retrieval", "LangChain builds apps", "PyTorch for ML"]
results = retriever.retrieve("What is RAG?", docs, k=2)
print(f"Top results: {results}")
```

### Q75: How to implement metadata filtering in RAG?
**A:** Filter documents by metadata before embedding search.

**Simple example**:
```python
import torch
from sentence_transformers import SentenceTransformer

class MetadataRAG:
    def __init__(self):
        self.model = SentenceTransformer('all-MiniLM-L6-v2')
        self.documents = []  # (text, embedding, metadata)

    def add_document(self, text, metadata):
        emb = self.model.encode(text, convert_to_tensor=True)
        self.documents.append({
            'text': text,
            'embedding': emb,
            'metadata': metadata
        })

    def retrieve(self, query, filters=None, k=2):
        # Filter by metadata
        candidates = self.documents
        if filters:
            candidates = [
                d for d in candidates
                if all(d['metadata'].get(k) == v for k, v in filters.items())
            ]

        if not candidates:
            return []

        # Semantic search
        query_emb = self.model.encode(query, convert_to_tensor=True)
        embs = torch.stack([d['embedding'] for d in candidates])
        scores = torch.mm(query_emb.unsqueeze(0), embs.T)[0]
        top_k = torch.topk(scores, k=min(k, len(candidates)))

        return [candidates[i] for i in top_k.indices]

# Usage
rag = MetadataRAG()
rag.add_document("RAG uses retrieval", {'source': 'wiki', 'year': 2023})
rag.add_document("LangChain builds apps", {'source': 'docs', 'year': 2024})

results = rag.retrieve("What is RAG?", filters={'year': 2023})
print(f"Filtered results: {[r['text'] for r in results]}")
```

### Q76: How to implement confidence scoring in RAG?
**A:** Add confidence estimates to retrieved results.

**Simple example**:
```python
import torch
from sentence_transformers import SentenceTransformer

class ConfidentRAG:
    def __init__(self):
        self.model = SentenceTransformer('all-MiniLM-L6-v2')

    def retrieve_with_confidence(self, query, documents, k=3):
        query_emb = self.model.encode(query, convert_to_tensor=True)
        doc_embs = self.model.encode(documents, convert_to_tensor=True)

        scores = torch.mm(query_emb.unsqueeze(0), doc_embs.T)[0]

        # Softmax for confidence
        confidences = torch.softmax(scores, dim=0)

        top_k = torch.topk(scores, k=k)

        results = []
        for idx, score in zip(top_k.indices, top_k.values):
            results.append({
                'document': documents[idx],
                'score': score.item(),
                'confidence': confidences[idx].item()
            })

        return results

# Usage
rag = ConfidentRAG()
docs = ["RAG uses retrieval", "LangChain builds apps", "PyTorch for ML"]
results = rag.retrieve_with_confidence("What is RAG?", docs, k=2)

for r in results:
    print(f"Doc: {r['document']}, Confidence: {r['confidence']:.3f}")
```

### Q77: How to use LangChain callbacks with PyTorch models?
**A:** Monitor PyTorch model calls in LangChain pipelines.

**Simple example**:
```python
from langchain.callbacks import StdOutCallbackHandler
from langchain.schema import LLMResult

class PyTorchCallback(StdOutCallbackHandler):
    def __init__(self):
        super().__init__()
        self.embedding_calls = 0
        self.generation_calls = 0

    def on_llm_start(self, serialized, prompts, **kwargs):
        self.generation_calls += 1
        print(f"Generation call #{self.generation_calls}")

    def on_llm_end(self, response: LLMResult, **kwargs):
        print(f"Generated {len(response.generations)} responses")

# Usage with LangChain
callback = PyTorchCallback()

# When using with chains:
# chain.run(query, callbacks=[callback])

print(f"Callback initialized")
```

### Q78: How to implement parent-child chunking in RAG?
**A:** Store both small chunks and their parent context.

**Simple example**:
```python
import torch
from sentence_transformers import SentenceTransformer

class ParentChildRAG:
    def __init__(self):
        self.model = SentenceTransformer('all-MiniLM-L6-v2')
        self.chunks = []  # (child_text, child_emb, parent_text)

    def add_document(self, text, chunk_size=100):
        # Create child chunks
        words = text.split()
        for i in range(0, len(words), chunk_size):
            child = ' '.join(words[i:i+chunk_size])
            child_emb = self.model.encode(child, convert_to_tensor=True)
            self.chunks.append({
                'child': child,
                'embedding': child_emb,
                'parent': text  # Full document
            })

    def retrieve(self, query, k=2):
        query_emb = self.model.encode(query, convert_to_tensor=True)
        embs = torch.stack([c['embedding'] for c in self.chunks])
        scores = torch.mm(query_emb.unsqueeze(0), embs.T)[0]
        top_k = torch.topk(scores, k=k)

        # Return parent context
        return [self.chunks[i]['parent'] for i in top_k.indices]

# Usage
rag = ParentChildRAG()
rag.add_document("RAG is great. " * 50, chunk_size=10)
results = rag.retrieve("What is RAG?", k=1)
print(f"Retrieved parent doc length: {len(results[0])}")
```

### Q79: How to implement query routing with PyTorch?
**A:** Route queries to different retrievers based on classification.

**Simple example**:
```python
import torch
from transformers import AutoTokenizer, AutoModelForSequenceClassification

class QueryRouter:
    def __init__(self):
        self.tokenizer = AutoTokenizer.from_pretrained("distilbert-base-uncased")
        self.model = AutoModelForSequenceClassification.from_pretrained(
            "distilbert-base-uncased",
            num_labels=2
        )
        # Labels: 0=technical, 1=general

    def route(self, query):
        inputs = self.tokenizer(query, return_tensors="pt", truncation=True)

        with torch.no_grad():
            outputs = self.model(**inputs)

        predicted_class = torch.argmax(outputs.logits, dim=1).item()

        if predicted_class == 0:
            return "technical_retriever"
        else:
            return "general_retriever"

# Usage
router = QueryRouter()
retriever_type = router.route("How does the API work?")
print(f"Route to: {retriever_type}")
```

### Q80: How to implement progressive retrieval in RAG?
**A:** Retrieve iteratively, adding more docs if needed.

**Simple example**:
```python
import torch
from sentence_transformers import SentenceTransformer

class ProgressiveRAG:
    def __init__(self, min_confidence=0.7):
        self.model = SentenceTransformer('all-MiniLM-L6-v2')
        self.min_confidence = min_confidence

    def retrieve(self, query, documents, initial_k=2, max_k=10):
        query_emb = self.model.encode(query, convert_to_tensor=True)
        doc_embs = self.model.encode(documents, convert_to_tensor=True)

        scores = torch.mm(query_emb.unsqueeze(0), doc_embs.T)[0]
        sorted_indices = torch.argsort(scores, descending=True)

        retrieved = []
        k = initial_k

        while k <= max_k:
            top_k_indices = sorted_indices[:k]
            top_score = scores[top_k_indices[0]].item()

            if top_score >= self.min_confidence:
                retrieved = [documents[i] for i in top_k_indices]
                break

            k += 2  # Increment

        return retrieved

# Usage
rag = ProgressiveRAG(min_confidence=0.5)
docs = ["RAG uses retrieval", "LangChain builds apps"] * 10
results = rag.retrieve("What is RAG?", docs)
print(f"Retrieved {len(results)} documents")
```

### Q81: How to use multimodal embeddings in RAG?
**A:** Combine text and image embeddings for multimodal retrieval.

**Simple example**:
```python
import torch
from transformers import CLIPProcessor, CLIPModel

class MultimodalRAG:
    def __init__(self):
        self.model = CLIPModel.from_pretrained("openai/clip-vit-base-patch32")
        self.processor = CLIPProcessor.from_pretrained("openai/clip-vit-base-patch32")

    def encode_text(self, texts):
        inputs = self.processor(text=texts, return_tensors="pt", padding=True)
        with torch.no_grad():
            text_features = self.model.get_text_features(**inputs)
        return text_features

    def similarity(self, query_text, doc_texts):
        query_emb = self.encode_text([query_text])
        doc_embs = self.encode_text(doc_texts)

        # Cosine similarity
        similarity = torch.nn.functional.cosine_similarity(
            query_emb.unsqueeze(1),
            doc_embs.unsqueeze(0),
            dim=2
        )
        return similarity[0]

# Usage
rag = MultimodalRAG()
docs = ["A photo of RAG system", "LangChain documentation"]
scores = rag.similarity("retrieval augmented generation", docs)
print(f"Scores: {scores}")
```

### Q82: How to implement document deduplication in RAG?
**A:** Remove duplicate or near-duplicate documents using embeddings.

**Simple example**:
```python
import torch
from sentence_transformers import SentenceTransformer

class DocumentDeduplicator:
    def __init__(self, threshold=0.9):
        self.model = SentenceTransformer('all-MiniLM-L6-v2')
        self.threshold = threshold

    def deduplicate(self, documents):
        embeddings = self.model.encode(documents, convert_to_tensor=True)

        unique_docs = []
        unique_embs = []

        for i, (doc, emb) in enumerate(zip(documents, embeddings)):
            if not unique_embs:
                unique_docs.append(doc)
                unique_embs.append(emb)
            else:
                # Check similarity with existing
                sims = torch.stack([
                    torch.cosine_similarity(emb, u_emb, dim=0)
                    for u_emb in unique_embs
                ])

                if torch.max(sims) < self.threshold:
                    unique_docs.append(doc)
                    unique_embs.append(emb)

        return unique_docs

# Usage
dedup = DocumentDeduplicator(threshold=0.95)
docs = ["RAG uses retrieval", "RAG uses retrieval", "Different doc"]
unique = dedup.deduplicate(docs)
print(f"Unique docs: {len(unique)}")
```

### Q83: How to implement time-aware RAG?
**A:** Weight recent documents higher in retrieval.

**Simple example**:
```python
import torch
from sentence_transformers import SentenceTransformer
from datetime import datetime, timedelta

class TimeAwareRAG:
    def __init__(self, decay_days=30):
        self.model = SentenceTransformer('all-MiniLM-L6-v2')
        self.decay_days = decay_days

    def time_weight(self, timestamp):
        days_old = (datetime.now() - timestamp).days
        weight = torch.exp(torch.tensor(-days_old / self.decay_days))
        return weight

    def retrieve(self, query, documents_with_dates, k=2):
        # documents_with_dates: [(text, timestamp), ...]
        docs = [d[0] for d in documents_with_dates]
        timestamps = [d[1] for d in documents_with_dates]

        query_emb = self.model.encode(query, convert_to_tensor=True)
        doc_embs = self.model.encode(docs, convert_to_tensor=True)

        # Semantic scores
        scores = torch.mm(query_emb.unsqueeze(0), doc_embs.T)[0]

        # Apply time weights
        time_weights = torch.tensor([
            self.time_weight(ts) for ts in timestamps
        ])
        final_scores = scores * time_weights

        top_k = torch.topk(final_scores, k=k)
        return [docs[i] for i in top_k.indices]

# Usage
rag = TimeAwareRAG(decay_days=30)
docs = [
    ("Old RAG doc", datetime.now() - timedelta(days=60)),
    ("Recent RAG doc", datetime.now() - timedelta(days=5))
]
results = rag.retrieve("What is RAG?", docs, k=1)
print(f"Top result: {results[0]}")
```

### Q84: How to use LangGraph for multi-query RAG?
**A:** Generate and combine results from multiple query variations.

**Simple example**:
```python
from langgraph.graph import Graph, END

def generate_queries(state):
    # Generate variations
    base = state['query']
    state['queries'] = [
        base,
        f"What is {base}?",
        f"Explain {base}"
    ]
    return state

def retrieve_all(state):
    # Mock retrieval
    state['all_results'] = {
        q: [f"Result for: {q}"]
        for q in state['queries']
    }
    return state

def fusion(state):
    # Combine results
    all_docs = []
    for docs in state['all_results'].values():
        all_docs.extend(docs)
    state['final_docs'] = list(set(all_docs))  # Deduplicate
    return state

# Build graph
workflow = Graph()
workflow.add_node("generate", generate_queries)
workflow.add_node("retrieve", retrieve_all)
workflow.add_node("fusion", fusion)

workflow.add_edge("generate", "retrieve")
workflow.add_edge("retrieve", "fusion")
workflow.add_edge("fusion", END)

workflow.set_entry_point("generate")

app = workflow.compile()
result = app.invoke({"query": "RAG"})
print(f"Final docs: {result['final_docs']}")
```

### Q85: How to implement RAG with structured data using PyTorch?
**A:** Encode structured data (tables, JSON) for retrieval.

**Simple example**:
```python
import torch
from sentence_transformers import SentenceTransformer
import json

class StructuredRAG:
    def __init__(self):
        self.model = SentenceTransformer('all-MiniLM-L6-v2')

    def encode_structured(self, data):
        # Convert structured data to text
        if isinstance(data, dict):
            text = ', '.join([f"{k}: {v}" for k, v in data.items()])
        elif isinstance(data, list):
            text = ', '.join(map(str, data))
        else:
            text = str(data)

        return self.model.encode(text, convert_to_tensor=True)

    def search(self, query, structured_docs):
        query_emb = self.model.encode(query, convert_to_tensor=True)

        doc_embs = torch.stack([
            self.encode_structured(doc) for doc in structured_docs
        ])

        scores = torch.mm(query_emb.unsqueeze(0), doc_embs.T)[0]
        best_idx = torch.argmax(scores)

        return structured_docs[best_idx]

# Usage
rag = StructuredRAG()
docs = [
    {"name": "RAG", "type": "technique", "year": 2020},
    {"name": "LangChain", "type": "framework", "year": 2022}
]
result = rag.search("What is RAG?", docs)
print(f"Result: {result}")
```

### Q86: How to implement citation tracking in RAG?
**A:** Track which documents contributed to the generated answer.

**Simple example**:
```python
import torch
from sentence_transformers import SentenceTransformer

class CitationRAG:
    def __init__(self):
        self.model = SentenceTransformer('all-MiniLM-L6-v2')

    def retrieve_with_citations(self, query, documents, k=3):
        query_emb = self.model.encode(query, convert_to_tensor=True)
        doc_embs = self.model.encode(documents, convert_to_tensor=True)

        scores = torch.mm(query_emb.unsqueeze(0), doc_embs.T)[0]
        top_k = torch.topk(scores, k=k)

        citations = []
        for idx, score in zip(top_k.indices, top_k.values):
            citations.append({
                'doc_id': idx.item(),
                'text': documents[idx],
                'relevance': score.item()
            })

        return citations

    def format_with_citations(self, answer, citations):
        formatted = answer + "\n\nSources:\n"
        for i, cite in enumerate(citations, 1):
            formatted += f"[{i}] {cite['text'][:50]}... (relevance: {cite['relevance']:.2f})\n"
        return formatted

# Usage
rag = CitationRAG()
docs = ["RAG uses retrieval", "LangChain builds apps", "PyTorch for ML"]
citations = rag.retrieve_with_citations("What is RAG?", docs, k=2)
answer = "RAG is a technique that combines retrieval with generation."
formatted = rag.format_with_citations(answer, citations)
print(formatted)
```

### Q87: How to implement graph-based RAG with PyTorch?
**A:** Use knowledge graphs with embeddings for structured retrieval.

**Simple example**:
```python
import torch
from sentence_transformers import SentenceTransformer

class GraphRAG:
    def __init__(self):
        self.model = SentenceTransformer('all-MiniLM-L6-v2')
        self.entities = {}  # entity -> embedding
        self.relations = []  # (entity1, relation, entity2)

    def add_triple(self, entity1, relation, entity2):
        # Add entities
        if entity1 not in self.entities:
            self.entities[entity1] = self.model.encode(entity1, convert_to_tensor=True)
        if entity2 not in self.entities:
            self.entities[entity2] = self.model.encode(entity2, convert_to_tensor=True)

        self.relations.append((entity1, relation, entity2))

    def find_related(self, query, k=3):
        query_emb = self.model.encode(query, convert_to_tensor=True)

        # Find similar entities
        entity_names = list(self.entities.keys())
        entity_embs = torch.stack(list(self.entities.values()))

        scores = torch.mm(query_emb.unsqueeze(0), entity_embs.T)[0]
        top_k = torch.topk(scores, k=min(k, len(entity_names)))

        # Get related triples
        top_entities = [entity_names[i] for i in top_k.indices]
        related_triples = [
            r for r in self.relations
            if r[0] in top_entities or r[2] in top_entities
        ]

        return related_triples

# Usage
graph_rag = GraphRAG()
graph_rag.add_triple("RAG", "uses", "retrieval")
graph_rag.add_triple("RAG", "augments", "generation")
graph_rag.add_triple("LangChain", "implements", "RAG")

related = graph_rag.find_related("What is RAG?", k=2)
print(f"Related triples: {related}")
```

### Q88: How to implement adaptive chunking based on content?
**A:** Dynamically adjust chunk size based on content density.

**Simple example**:
```python
import torch
from sentence_transformers import SentenceTransformer

class AdaptiveChunker:
    def __init__(self, min_chunk=100, max_chunk=500):
        self.model = SentenceTransformer('all-MiniLM-L6-v2')
        self.min_chunk = min_chunk
        self.max_chunk = max_chunk

    def calculate_density(self, text):
        # Information density heuristic
        unique_words = len(set(text.split()))
        total_words = len(text.split())
        return unique_words / total_words if total_words > 0 else 0

    def chunk(self, text):
        sentences = text.split('. ')
        chunks = []
        current_chunk = []
        current_size = 0

        for sentence in sentences:
            sentence_len = len(sentence.split())
            density = self.calculate_density(sentence)

            # Adjust target based on density
            target_size = int(self.min_chunk + (1 - density) * (self.max_chunk - self.min_chunk))

            if current_size >= target_size:
                chunks.append('. '.join(current_chunk))
                current_chunk = [sentence]
                current_size = sentence_len
            else:
                current_chunk.append(sentence)
                current_size += sentence_len

        if current_chunk:
            chunks.append('. '.join(current_chunk))

        return chunks

# Usage
chunker = AdaptiveChunker()
text = "RAG is great. It uses retrieval. " * 20
chunks = chunker.chunk(text)
print(f"Created {len(chunks)} adaptive chunks")
```

### Q89: How to use LangChain with custom PyTorch vector stores?
**A:** Implement LangChain's VectorStore interface with PyTorch backend.

**Simple example**:
```python
from langchain.vectorstores.base import VectorStore
from langchain.schema import Document
from sentence_transformers import SentenceTransformer
import torch

class PyTorchVectorStore(VectorStore):
    def __init__(self):
        self.model = SentenceTransformer('all-MiniLM-L6-v2')
        self.documents = []
        self.embeddings = []

    def add_texts(self, texts, metadatas=None):
        for i, text in enumerate(texts):
            emb = self.model.encode(text, convert_to_tensor=True)
            self.documents.append(text)
            self.embeddings.append(emb)
        return [str(i) for i in range(len(texts))]

    def similarity_search(self, query, k=4):
        query_emb = self.model.encode(query, convert_to_tensor=True)

        if not self.embeddings:
            return []

        embs = torch.stack(self.embeddings)
        scores = torch.mm(query_emb.unsqueeze(0), embs.T)[0]
        top_k = torch.topk(scores, k=min(k, len(self.documents)))

        return [Document(page_content=self.documents[i]) for i in top_k.indices]

    @classmethod
    def from_texts(cls, texts, embedding=None, metadatas=None):
        store = cls()
        store.add_texts(texts, metadatas)
        return store

# Usage
store = PyTorchVectorStore.from_texts(["RAG uses retrieval", "LangChain builds apps"])
results = store.similarity_search("What is RAG?", k=1)
print(f"Result: {results[0].page_content}")
```

### Q90: How to implement evaluation metrics for RAG systems?
**A:** Measure retrieval and generation quality with PyTorch.

**Simple example**:
```python
import torch
from sentence_transformers import SentenceTransformer

class RAGEvaluator:
    def __init__(self):
        self.model = SentenceTransformer('all-MiniLM-L6-v2')

    def retrieval_precision(self, retrieved, relevant):
        """Precision: relevant retrieved / total retrieved"""
        retrieved_set = set(retrieved)
        relevant_set = set(relevant)
        hits = len(retrieved_set & relevant_set)
        return hits / len(retrieved_set) if retrieved_set else 0

    def retrieval_recall(self, retrieved, relevant):
        """Recall: relevant retrieved / total relevant"""
        retrieved_set = set(retrieved)
        relevant_set = set(relevant)
        hits = len(retrieved_set & relevant_set)
        return hits / len(relevant_set) if relevant_set else 0

    def answer_faithfulness(self, answer, context):
        """Semantic similarity between answer and context"""
        answer_emb = self.model.encode(answer, convert_to_tensor=True)
        context_emb = self.model.encode(context, convert_to_tensor=True)
        similarity = torch.cosine_similarity(answer_emb, context_emb, dim=0)
        return similarity.item()

    def answer_relevance(self, query, answer):
        """Semantic similarity between query and answer"""
        query_emb = self.model.encode(query, convert_to_tensor=True)
        answer_emb = self.model.encode(answer, convert_to_tensor=True)
        similarity = torch.cosine_similarity(query_emb, answer_emb, dim=0)
        return similarity.item()

# Usage
evaluator = RAGEvaluator()

# Retrieval metrics
precision = evaluator.retrieval_precision(
    retrieved=["doc1", "doc2", "doc3"],
    relevant=["doc1", "doc4"]
)
print(f"Precision: {precision:.2f}")

# Generation metrics
faithfulness = evaluator.answer_faithfulness(
    answer="RAG uses retrieval to augment generation",
    context="RAG combines retrieval with LLM generation"
)
print(f"Faithfulness: {faithfulness:.2f}")

relevance = evaluator.answer_relevance(
    query="What is RAG?",
    answer="RAG is retrieval-augmented generation"
)
print(f"Relevance: {relevance:.2f}")
```

---

## Conclusion

PyTorch essentials for LLM development:

**Key Takeaways**:
1. **Start simple**: Master tensors, autograd, basic nn.Module
2. **Use pretrained models**: Leverage Hugging Face ecosystem
3. **Optimize memory**: Use gradient checkpointing, mixed precision, LoRA
4. **Monitor training**: Track gradients, losses, use debugging tools
5. **Scale efficiently**: Use DDP, FSDP for multi-GPU training
6. **Stay updated**: PyTorch evolves rapidly with new optimizations

**RAG & LangChain Essentials**:
1. **Embeddings**: Use sentence-transformers for semantic search
2. **Vector stores**: FAISS, Chroma, or custom PyTorch implementations
3. **Retrieval strategies**: Hybrid search, re-ranking, multi-vector
4. **LangChain integration**: HuggingFacePipeline, custom embeddings
5. **LangGraph workflows**: Multi-step pipelines, conditional routing
6. **Evaluation**: Track precision, recall, faithfulness, relevance

**Common Tips**:
- Always use `model.eval()` during inference
- Use `torch.no_grad()` to save memory when not training
- Set random seeds for reproducibility
- Profile code to find bottlenecks
- Use TensorBoard or W&B for experiment tracking
- Cache embeddings to optimize RAG performance
- Implement proper chunking strategies for better retrieval
- Monitor RAG metrics: retrieval quality and generation relevance

---

*Document Version: 2.0*
*Last Updated: 2025-01-23*
*Total Questions: 90 (40 foundational + 50 RAG/LangChain/LangGraph)*
