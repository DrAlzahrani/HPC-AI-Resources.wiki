# 🚀✨ HPC: Deep Neural Network (DNN) Workshop! 🌟✨

## 🎯 **Goal**
📊 Learn how to build, train, and visualize a **Deep Neural Network (DNN)** using **PyTorch and HPC**. We will use the **Places365 dataset** and leverage **multi-GPU distributed training** on **CSUSB's HPC cluster**. No prior experience is needed—just bring your curiosity and creativity! 🚀

---

## 📌 **What You Will Learn** 🧠💡  

✅ Understanding large datasets and their significance 📂 <br>
✅ Preparing and processing real-world data at scale 🔍 <br>
✅ Building a **Deep Neural Network** optimized for **HPC** 🏗️ <br>
✅ Training and evaluating a **DNN using multi-GPU acceleration** 🔄 <br> 
✅ Visualizing training results 📈  <br>
✅ Hands-on coding with **PyTorch, DistributedDataParallel (DDP), and HPC** 💻  <br>

---

## 🔑 **1. Key Terminologies in High-Performance Computing (HPC) Deep Neural Networks** 🧠  

🖥️ CPU vs. GPU

This image illustrates the difference between a CPU (Central Processing Unit) and a GPU (Graphics Processing Unit):

<img width="450" alt="Screenshot 2025-03-11 at 6 07 07 PM" src="https://github.com/user-attachments/assets/af1f80eb-a9e7-451a-bf22-22ad55372859" />


**CPU (left side)**: Contains only a few powerful cores optimized for sequential processing. It handles general-purpose computing tasks efficiently but struggles with massively parallel workloads.

**GPU (right side)**: Contains thousands of smaller cores designed for parallel processing. GPUs are highly efficient for matrix operations and deep learning computations, making them ideal for high-performance computing (HPC) tasks.

By leveraging GPUs over CPUs, deep learning models can process massive datasets faster and scale training workloads efficiently.

#### 🚀 **Parallel Computing**

- The technique of performing multiple computations simultaneously using multiple processors or cores.
- Essential for deep learning models, allowing faster training by distributing workloads across GPUs or nodes.

#### 🚀 **Distributed Computing**

- Splitting tasks across multiple nodes (computers) in an HPC cluster to enhance computational efficiency.
- Used in deep learning for training large models with massive datasets.

#### 🚀 **Tensor Cores**

- Hardware components within modern GPUs designed to accelerate matrix multiplications, crucial for AI workloads.
- Provide significant speedups in deep learning computations.

#### 🚀 **Why These Concepts Matter?**
- These HPC concepts **enable large-scale AI training**, reducing training times from weeks to hours.
- They allow deep learning models to **scale efficiently**, making cutting-edge AI research possible.

By leveraging **parallel processing, distributed computing, and GPU acceleration**, we can train deep learning models on massive datasets faster than ever before! 🚀  

---
## 🔍 **1: Access HPC Terminal via JupyterHub**

We will use CSUSB’s High-Performance Computing (HPC) system to run our AI code. Follow these steps to access JupyterHub on HPC.

## 🚀 **Step 1**: Log In to HPC with CI Logon 🔐

Let’s get you authenticated! Here’s how:

1️⃣ Go to [CSUSB HPC](https://csusb-hpc.nrp-nautilus.io/) if you're a student or teacher at [CSUSB](https://csusb.edu/). If not, follow the steps [here](https://github.com/DrAlzahrani/HPC-AI-Resources/wiki/Extra-Steps-to-Connect-to-HPC).<br>
2️⃣ Click CI Logon to log in using your school account.<br>
⚠️ Reminder: If your server is still running from the last workshop, make sure to shut it down to adjust the HPC settings. Go to **File > Hub Control Panel > Stop Server** to properly shut it down.<br>
3️⃣ Select GPU & Image.<br>

Once logged in under **Advanced Options**, set the following values:  

- **GPUs**: 1

- **GPU Type**: **RTX A5000**

- **Cores**: 4 (default)

- **RAM**: 16 GB (default)

- In the **Image selection**, pick **Stack PyTorch 2**.  

⚠️ Tip: If you see an error about “Insufficient GPU” or no nodes available, it means the selected GPU is currently busy. You can either try again later or select a different GPU type to continue.

4️⃣ After logging in, Welcome to JupyterLab

---

## 🔍 **2. Hands-on: Loading a Large Dataset on HPC**

Once we have access to JupyterHub we can begin loading our dataset!

## 🖥️ **Step 1**: Launch Your JupyterHub Server

Your HPC Jupyter environment is ready—let’s start coding!

1️⃣ Check Out the Launcher Page

- You’ll see several options such as:
- Notebook: Start a Jupyter Notebook (e.g., Python 3 🐍).
- Console: Open a Python console for quick commands 📟.
- Other: Access Terminal, Text File, Markdown File, or Help 📚.

2️⃣ Open a Notebook or File

- Click Notebook → Python 3 (ipykernel) to start coding! ✍️
- You can also browse and open existing files. 📂

3️⃣ Run Your Code & Save Your Work

- Type your Python code and press **Shift + Enter** to run or **Click Run** (▶).
- Save often to keep your work safe! 💾

❓ **Why Use a RTX A5000 GPU?**

- We are working with **huge datasets** that require powerful GPUs for efficient computation. 

## 📂 Step 2: Load the Places365 Dataset

🏞️ **Places365** (PyTorch)
- A large-scale dataset used for **scene classification**.
- Contains **~1.8 million** images spanning **365 categories**.
- Needs **significant GPU power** for training deep neural networks.

### **➕🐍 Add a New Code Cell**    

1️⃣ Click **+ Code** in Jupyter Notebook to add a new code cell.  
2️⃣ Copy and paste the following code:  

🔗 [ChatGPT prompt to generate the code](https://chatgpt.com/s/t_6913b566a5048191b1e186a6ba46b621)

```python
import os
import torch
import torchvision
import torchvision.transforms as transforms


# Ensure the dataset directory exists before os.makedirs
root = "~/datasets"
os.makedirs(root, exist_ok=True)


# Device before device definition
device = torch.device("cuda" if torch.cuda.is_available() else "cpu")


# Transforms (keep the original settings)
transform = transforms.Compose([
    transforms.Resize((256, 256)),
    transforms.ToTensor(),
    transforms.Normalize((0.5, 0.5, 0.5), (0.5, 0.5, 0.5))
])


# Datasets (same as original; no 'small' flag)
train_dataset = torchvision.datasets.Places365(
    root=root,
    split="train-standard",
    small=False,
    transform=transform,
    download=True
)

val_dataset = torchvision.datasets.Places365(
    root=root,
    split="val",
    small=False,
    transform=transform,
    download=True
)


# DataLoaders (only change: num_workers=0 for JupyterHub stability)
train_loader = torch.utils.data.DataLoader(
    train_dataset,
    batch_size=512,
    shuffle=True,
    num_workers=0,
    pin_memory=True
)

val_loader = torch.utils.data.DataLoader(
    val_dataset,
    batch_size=512,
    shuffle=False,
    num_workers=0,
    pin_memory=True
)


print(f"Dataset loaded: Places365 with {len(train_dataset)} training images.")

```

🔗 [ChatGPT explanation for the code](https://chatgpt.com/share/69013586-91bc-8010-ac1f-45c37d0800f7)

3️⃣ **Click Run (▶) and check the output!** 

✅ Dataset Loaded Successfully! You should now see the number of training images available in the Places365 dataset. 🏞️📊🎉

---

## 🏗️ **3. Building and Training a Deep Neural Network on HPC**

### Define a CNN Model

### **➕🐍 Add a New Code Cell**    

1️⃣ Click **+ Code** in Jupyter Notebook to add a new code cell.  
2️⃣ Copy and paste the following code:  

🔗 [ChatGPT prompt to generate the code](https://chatgpt.com/share/69013690-0fc0-8010-932f-9d9026780b9d)

```python
import torch
import torch.nn as nn
import torch.optim as optim


# Fallback device assignment
device = device if 'device' in globals() else torch.device("cuda" if torch.cuda.is_available() else "cpu")


# Define a deep convolutional neural network (CNN)
class DeepCNN(nn.Module):
    def __init__(self):
        super(DeepCNN, self).__init__()
        
        # First convolutional layer: input RGB image (3 channels), output 64 feature maps
        self.conv1 = nn.Conv2d(in_channels=3, out_channels=64, kernel_size=3, stride=1, padding=1)
        self.relu = nn.ReLU()
        
        # Second convolutional layer: input 64 feature maps, output 128 feature maps
        self.conv2 = nn.Conv2d(in_channels=64, out_channels=128, kernel_size=3, stride=1, padding=1)
        
        # Max pooling layer to reduce spatial dimensions by half
        self.pool = nn.MaxPool2d(kernel_size=2, stride=2)
        
        # Add global average pooling to avoid gigantic FC
        self.gap = nn.AdaptiveAvgPool2d((1, 1))  # After GAP: features = 128
        
        # Fully connected layers
        self.fc1 = nn.Linear(128, 1024)
        self.fc2 = nn.Linear(1024, 365)

    def forward(self, x):
        # Input: (N, 3, 256, 256)
        x = self.conv1(x)        # -> (N, 64, 256, 256)
        x = self.relu(x)
        x = self.pool(x)         # -> (N, 64, 128, 128)
        
        x = self.conv2(x)        # -> (N, 128, 128, 128)
        x = self.relu(x)
        x = self.pool(x)         # -> (N, 128, 64, 64)
        
        x = self.gap(x)          # -> (N, 128, 1, 1)
        x = x.view(x.size(0), -1)  # Flatten -> (N, 128)
        
        x = self.fc1(x)
        x = self.relu(x)
        x = self.fc2(x)
        return x


# Create the model and move it to device
model = DeepCNN().to(device)
print("Model created!")

```

🔗 [ChatGPT explanation for the code](https://chatgpt.com/share/690136f3-40d4-8010-ab66-1674a01a4e6f)

3️⃣ **Click Run (▶) and check the output!** 

✅ Model created successfully! Your deep CNN is now ready for training. 🧠📊🎉

---

## 🏗️ **4. Evaluating the Model**

### Evaluate Model on Test Data

### **➕🐍 Add a New Code Cell**    
1️⃣ Click **+ Code** in Jupyter Notebook to add a new code cell.  
2️⃣ Copy and paste the following code:  

🔗 [ChatGPT prompt to generate the code](https://chatgpt.com/s/t_6916c6a8e67081918678b4f8cadf9eb4)

```python

from torchvision import datasets, transforms
from torch.utils.data import DataLoader

# Transform (same as training)
transform = transforms.Compose([
    transforms.Resize((256, 256)),
    transforms.ToTensor(),
])

root = "./places365_small"

# Use the small dataset to avoid HPC timeouts
test_dataset = datasets.Places365(
    root=root,
    split="val",
    small=True,
    transform=transform,
    download=True
)

test_loader = DataLoader(test_dataset, batch_size=32, shuffle=False)

print("Test loader created with", len(test_dataset), "samples.")

```

3️⃣ Click **+ Code** in Jupyter Notebook to add a new code cell.  
4️⃣ Copy and paste the following code:  
 

🔗 [ChatGPT prompt to generate the code](https://chatgpt.com/share/69013146-e4e4-8010-b22b-5d01493dd7fb)

```python

import torch

# Fallbacks & sanity checks
device = device if 'device' in globals() else torch.device("cuda" if torch.cuda.is_available() else "cpu")
assert 'model' in globals(), "Model instance 'model' not found. Create the model first."
assert 'test_loader' in globals(), "DataLoader 'test_loader' not found. Create the test loader first."

model.to(device)
model.eval()

correct = 0
total = 0

with torch.no_grad():
    for inputs, labels in test_loader:
        inputs = inputs.to(device, non_blocking=True)
        labels = labels.to(device, non_blocking=True)

        outputs = model(inputs)
        predicted = outputs.argmax(dim=1)
        total += labels.size(0)
        correct += (predicted == labels).sum().item()

if total > 0:
    accuracy = 100.0 * correct / total
    print(f"Test Accuracy: {accuracy:.2f}% 🎯")
else:
    print("Test set is empty; accuracy is undefined.")

```

🔗 [ChatGPT explanation for the code](https://chatgpt.com/share/690131a2-6e78-8010-83a4-d68b906e2c06)

3️⃣ **Click Run (▶) and check the output!** 

✅ Model evaluation complete! You should now see the test accuracy displayed as a percentage. 🎯📊🎉

---

## 🔮 5. Making Predictions

### Making Predictions

### **➕🐍 Add a New Code Cell**    

1️⃣ Click **+ Code** in Jupyter Notebook to add a new code cell.  
2️⃣ Copy and paste the following code:   

🔗 [ChatGPT prompt to generate the code](https://chatgpt.com/share/69013205-5cac-8010-b246-204b61830fe7)

```python
import torch

# Fallback & check
device = device if 'device' in globals() else torch.device("cuda" if torch.cuda.is_available() else "cpu")
assert 'model' in globals(), "Model instance 'model' not found. Create/load the model first."

model.to(device)
model.eval()

with torch.no_grad():
    # Random RGB sample shaped like your training input
    new_sample = torch.randn(1, 3, 256, 256, device=device)
    prediction = model(new_sample)
    predicted_class = prediction.argmax(dim=1).item()

print(f"Predicted Class: {predicted_class} 🎯")

```

🔗 [ChatGPT explanation for the code](https://chatgpt.com/share/6901326f-3e60-8010-8c43-3279f4aa7a59)

3️⃣ **Click Run (▶) and check the output!** 

✅ Prediction complete! You should now see the predicted class for the random test image. 🎯📊🎉


---

## 🎉 6. Wrap-Up & Next Steps

🎯 Congratulations! You’ve just built and trained your first Deep Neural Network on HPC! 🚀

✅ Loaded and prepared the dataset 📂<br>
✅ Built a deep learning model optimized for multi-GPU HPC training 🏗️<br>
✅ Trained the model using distributed computing 🔄<br>
✅ Evaluated its accuracy on Places365 📊<br>
✅ Made predictions using the trained model 🎯<br>

📌 **Next Workshop** : [🚀 Intro to HPC, AI & Jupyter](https://github.com/DrAlzahrani/HPC-AI-Resources/wiki/hpc-intro-llms)

### **🔗 Additional AI Resources** 📚

- [Project Jupyter Documentation](https://docs.jupyter.org/en/latest/)     
- [Python Introduction](https://www.w3schools.com/python/python_intro.asp) (Use only the two green buttons “Previous” and “Next” to navigate the tutorial and avoid ads.)<br>      
- [Fundamentals of Facial Recognition](https://learn.microsoft.com/en-us/training/modules/detect-analyze-faces/)
- [ACCESS CI](https://access-ci.org/get-started/for-educators/) (Free access to HPC for all using the Advanced Cyberinfrastructure Coordination Ecosystem: Services & Support (ACCESS) U.S. government program)

🚀 Keep learning and see you at the next workshop! 🎉
---

### 📝 Workshop Feedback Survey 

Thanks for completing this workshop!🎆

We'd love to hear what you think so we can make future workshops even better. 💡

📌 **[Survey link](https://docs.google.com/forms/d/e/1FAIpQLSfqnVP2EwGiwS1RLEvOUH8po0QTlQngSONuWELZ6d-YV5ulyg/viewform)**

---