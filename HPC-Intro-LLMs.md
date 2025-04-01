# 🚀 ✨  HPC: Introduction to Large Language Models (LLMs) ✨ 🚀 

## 🎯  Goal

🤖  Learn how to efficiently run Large Language Models (LLMs) on **High-Performance 
Computing (HPC) systems**, leveraging **JupyterLab** for scalable text generation and 
question-answering tasks. Whether you're new to LLMs or HPC, this hands-on workshop will 
guide you through the essentials! 🚀 

---

## 📌  What You Will Learn 🧠 💡 

✅  Why use **HPC** for running LLMs? 🚀   
✅  How to access and navigate **CSUSB HPC & JupyterLab** 🖥   
✅  Install essential Libraries and Kaggle dataset ✍   
✅  How to run **pre-trained LLMs on HPC** for faster processing ⏩   
✅  Using **Hugging Face Transformers** for text generation and QA  
✅  Working with a **Kaggle dataset** for real-world applications 📊   

---

## 🏆  1. Why use **HPC** for running LLMs? 🚀 

### 🚀  The Power of High-Performance Computing (HPC)

LLMs are computationally expensive! Running them on personal devices can be **slow**, 
**memory-intensive**, and sometimes **impossible**. HPC systems solve this by:

- **Parallelizing workloads** for faster execution ⚡ 

- **Providing GPU acceleration** to handle large-scale deep learning models 🎮 

- **Handling large datasets** efficiently 📊 

💡  *Think: What AI tasks can benefit from HPC? Jot down your ideas! 📝 *

---

## 🔥  2. How to access and navigate **CSUSB HPC & JupyterLab** 🖥 

Once you sign in to the CSUSB HPC portal, follow these steps to configure and launch your 
server:

### Step 1: Access the HPC JupyterHub   

Go to [CSUSB HPC](https://csusb-hpc.nrp-nautilus.io/) if you're a student or teacher at CSUSB. If not, follow the steps here [Extra Steps to Connect to HPC](https://github.com/DrAlzahrani/HPC-AI-Resources/wiki/Extra-Steps-to-Connect-to-HPC)

1️⃣  Log into [CSUSB HPC Portal](https://csusb-hpc.nrp-nautilus.io/) using your school 
credentials.   
2️⃣  Click CI Logon and authenticate.
### Step 2: Configure Your Server   

1️⃣  Click Start My Server or Launch Server if prompted.   
2️⃣  Under Advanced Options, adjust the following:   

- GPUs: 2

- GPU Type: Leave as Any

- Cores: 4 (default)

- RAM: 16 GB (default)

 

3️⃣  Under Image, select:   

✅  Stack Datascience   

### Step 3: Start Your Server   

1️⃣  Scroll down and click Start to launch the server.   
2️⃣  Wait for the server to initialize. Once it is ready, JupyterHub will open in a new tab.

✅  Now your server is ready for the workshop! 🚀 

---

## 🔧  3. Install essential Libraries and Kaggle dataset ✍   

### **➕ 🐍  Add a New Code Cell**  

  

1️⃣  Click **+ Code** in Jupyter Notebook to add a new code cell.  
2️⃣  Copy and paste the following code:  

    

🔗  [ChatGPT prompt to generate the code](https://chatgpt.com/share/67eb5abb-0af8-800b-9b60-4154d5672d07)

```bash

# Install essential Python libraries for data manipulation and analysis

!pip install --user pandas  

# Install seaborn for data visualization, useful for plotting and analyzing trends

!pip install --user seaborn  

# Install matplotlib for creating static, animated, and interactive visualizations

!pip install --user matplotlib  

# Install Kaggle API to download datasets directly from Kaggle into the HPC environment

!pip install --user kaggle  

# Temporarily add Kaggle to system PATH

!export PATH=~/.local/bin:$PATH  

# Permanently add Kaggle to system PATH

!echo 'export PATH=~/.local/bin:$PATH' >> ~/.bashrc 
# Apply changes immediately

!source ~/.bashrc  

# Create a new directory for dataset storage

!mkdir -p ~/playstore_data  

# Navigate into the dataset directory

!cd ~/playstore_data  

# Download the Google Playstore dataset from Kaggle

!kaggle datasets download -d gauthamp10/google-playstore-apps  

# Unzip the downloaded dataset

!unzip google-playstore-apps.zip  

# List extracted files to confirm successful download

!ls -lh  

```

🔗  [ChatGPT explanation for the code](https://chatgpt.com/share/67eb5e1d-9974-800b-84a7-ceec827a3e81)

3️⃣  **Click Run (▶) and check the output!** 

✅  **Success!** Dataset downloaded and ready for analysis. 🎉 

---

## 🤖  4. How to run **pre-trained LLMs on HPC** for faster processing ⏩  

## 🏗  Step 1: Load Dataset into Jupyter Notebook

1️⃣  In **JupyterLab**, open a **new notebook** (Python 3 Kernel).  
2️⃣  In the first code cell, run:  

  

🔗  [ChatGPT prompt to generate the code](https://chatgpt.com/share/67eb5fd5-e628-800b-aec0-b30566644a25)

```python

# Importing the pandas library
import pandas as pd

# Defining the file path for the CSV file
file_path = '~/playstore_data/Google-Playstore.csv'

# Loading the CSV file into a Pandas DataFrame
df = pd.read_csv(file_path)

# Displaying the first few rows of the dataset to get an overview
print("First few rows of the dataset:")
print(df.head())

# Printing the column names to understand the structure of the dataset
print("\nColumn names in the dataset:")
print(df.columns)


```

🔗  [ChatGPT explanation for the code](https://chatgpt.com/share/67eb604e-a088-800b-aa4b-fc119455f325)


3️⃣  **Click Run (▶) and check the output!** 

 

✅  **Success!** Dataset is now loaded into your notebook and ready for analysis.

## ✍  Step 2: Using **Hugging Face Transformers** for text generation and QA  

This step demonstrates how an LLM can generate text based on a given prompt.

### **➕ 🐍  Add a New Code Cell**    

1️⃣  Click **+ Code** in Jupyter Notebook to add a new code cell.  
2️⃣  Copy and paste the following code:  

🔗  [ChatGPT prompt to generate the code](https://chatgpt.com/share/67eb61f7-8edc-800b-bbf6-1a8cf29ffb7c)

3️⃣  import the necessary library:

```python

# Import Hugging Face pipeline

from transformers import pipeline  

```

4️⃣  Load the GPT-2 model, which is a pre-trained language model:

🔗  [ChatGPT prompt to generate the code](https://chatgpt.com/share/67e503cf-3fa8-800b-bb16-a1301ceb6602)

```python

# Define text generation task

task = "text-generation"  

# Specify model name

model_name = "gpt2"  

# Load the pre-trained GPT-2 model

generator = pipeline(task, model=model_name)  

```

5️⃣  Generate text based on a given prompt:

```python

# Define input prompt

prompt = "Once upon a time, in a futuristic city,"  

# Set maximum number of new tokens

max_tokens = 50  

# Generate text based on prompt

output = generator(prompt, max_new_tokens=max_tokens)  

# Extract generated text

generated_story = output[0]['generated_text']  
# Print generated story

print("Generated Story:")  

print(generated_story)  

```
🔗  [ChatGPT explanation for the code](https://chatgpt.com/share/67eb626a-2720-800b-a4a0-1f4f7f831651)


6️⃣  **Click Run (▶) and check the output!** 

  

✅  Text generation complete! You should now see a futuristic story generated by GPT-2. 📖 🚀
🎉 

💡  **Challenge:** Modify the `prompt` variable to explore different stories.

## 🤔  Step 3: Analyze App Descriptions with GPT-2

Instead of manually writing descriptions, let’s use GPT-2 to generate app descriptions 
automatically.

### **➕ 🐍  Add a New Code Cell**    

1️⃣  Click **+ Code** in Jupyter Notebook to add a new code cell.  
2️⃣  Copy and paste the following code:  

🔗  [ChatGPT prompt to generate the code](https://chatgpt.com/share/67eb63d0-c008-800b-b164-b056dd7579cc)

3️⃣  Extract app names and format them into prompts:

```python

# Extract app names from dataset

app_names = playstore_df['App Name'].dropna()  

# Convert app names into prompts for description generation

app_descriptions = [f"{str(app)} is an app that " for app in app_names]  

```

4️⃣  Use GPT-2 to generate descriptions for each app:

```python

# Select first 10 app names to generate descriptions

selected_apps = app_descriptions[:10]  

# Set max tokens for generated descriptions

max_description_tokens = 50  

# Generate text for app descriptions

outputs = generator(selected_apps, max_new_tokens=max_description_tokens)  

```


5️⃣  Print generated app descriptions:

```python

# Print generated descriptions for each app

print("Generated App Descriptions:")  
for app, output in zip(playstore_df['App Name'][:10], outputs):  

    generated_text = output[0]['generated_text']  

    print(f"{app}: {generated_text}")  

```
🔗  [ChatGPT explanation for the code](https://chatgpt.com/share/67eb6438-a558-800b-9d3f-3b879acb5820)


6️⃣  **Click Run (▶) and check the output!** 

✅  App descriptions generated! You should now see AI-generated descriptions for the first 10 
apps. 📱 ✨ 🎉 

💡  **Challenge:** Try processing more than 10 apps to analyze the variety of AI-generated text.

---

## 🎯 4. Wrap-Up & Next Steps
🎉 Congratulations! You learned how to:
- ✅ Access **HPC & JupyterLab** 🖥️
- ✅ Install **LLM dependencies on HPC** 🔧
- ✅ Download and analyze **Kaggle datasets** 📊
- ✅ Use **GPT-2 for text generation** ✍️
- ✅ Apply AI to real-world app descriptions 🏗️

🚀 **Next Workshop:** [📚 LLM + RAG (AI-Powered Search)](https://github.com/DrAlzahrani/HPC-AI-Resources/wiki/hpc-llm-rag)


### 🔗 Additional Resources 📚
- [Project Jupyter Documentation](https://docs.jupyter.org/en/latest/)     
- [Python Introduction](https://www.w3schools.com/python/python_intro.asp) (Use only the two green buttons “Previous” and “Next” to navigate the tutorial and avoid ads.)<br>      
- [Microsoft Learn: Introduction to large language models](https://learn.microsoft.com/en-us/training/modules/introduction-large-language-models/)
- [ACCESS CI](https://access-ci.org/get-started/for-educators/) (Free access to HPC for all using the Advanced Cyberinfrastructure Coordination Ecosystem: Services & Support (ACCESS) U.S. government program) 

🎉 **Keep exploring AI, and see you at the next workshop!** 🚀

---

### 📝 Workshop Feedback Survey 

Thanks for completing this workshop!🎆

We'd love to hear what you think so we can make future workshops even better. 💡

📌 **[Survey link](https://docs.google.com/forms/d/e/1FAIpQLSfqnVP2EwGiwS1RLEvOUH8po0QTlQngSONuWELZ6d-YV5ulyg/viewform)**

---