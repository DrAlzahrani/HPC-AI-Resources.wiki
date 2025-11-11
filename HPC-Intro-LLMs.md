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

Go to [CSUSB HPC](https://csusb-hpc.nrp-nautilus.io/) if you're a student or teacher at [CSUSB](https://csusb.edu/). If not, follow the steps [here](https://github.com/DrAlzahrani/HPC-AI-Resources/wiki/Extra-Steps-to-Connect-to-HPC).


1️⃣  Log into [CSUSB HPC Portal](https://csusb-hpc.nrp-nautilus.io/) using your school 
credentials.   
2️⃣  Click CI Logon and authenticate.
### Step 2: Configure Your Server   

💡 Important: If you’ve already started a Jupyter server before changing GPU or image settings, you must stop the existing server first.

Go to File → Hub Control Panel → Stop Server, wait a few seconds, then relaunch with your new configuration.

This ensures the new GPU nodes are allocated properly and prevents “node unavailable” errors.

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

  

1️⃣  Click the **Blue + Sign at the Top Left**, select Python 3 (ipykernel)  
2️⃣  Click **+ Code** in Jupyter Notebook to add a new code cell.  
3️⃣  Copy and paste the following code:  

    

🔗  [ChatGPT prompt to generate the code](https://chatgpt.com/share/690d6b12-27f4-8010-a19e-91940ecf1860)

```bash

# Install essential Python libraries for data manipulation and visualization
!pip install --user pandas seaborn matplotlib kaggle

# Import necessary libraries
import os

# Create a new directory for the dataset
os.makedirs('playstore_data', exist_ok=True)

# Download the dataset from Kaggle
# (In some environments, Kaggle authentication is already set up)
!kaggle datasets download -d gauthamp10/google-playstore-apps -p playstore_data

# Unzip the dataset
!unzip -o playstore_data/google-playstore-apps.zip -d playstore_data

# List files to confirm
!ls -lh playstore_data

```

🔗  [ChatGPT explanation for the code](https://chatgpt.com/share/690d6c54-e630-8010-8900-3102f3622f3c)

3️⃣  **Click Run (▶) and check the output!** 

✅  **Success!** Dataset downloaded and ready for analysis. 🎉 

---

## 🤖  4. How to run **pre-trained LLMs on HPC** for faster processing ⏩  

## 🏗  Step 1: Load Dataset into Jupyter Notebook

1️⃣  In **JupyterLab**, open a **new notebook** (Python 3 Kernel).  
2️⃣  In the first code cell, run:  

  

🔗  [ChatGPT prompt to generate the code](https://chatgpt.com/share/69005bc2-7290-8010-a434-e51a822cb1e4)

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

🔗  [ChatGPT explanation for the code](https://chatgpt.com/share/69005c8d-6e80-8010-8cd5-9b02b9ad583c)


3️⃣  **Click Run (▶) and check the output!** 

 

✅  **Success!** Dataset is now loaded into your notebook and ready for analysis.  

⚠️ **Tip:** If you get an error when running this, try to run the cell again.

## ✍  Step 2: Using **Hugging Face Transformers** for text generation and QA  

This step demonstrates how an LLM can generate text based on a given prompt.

### **➕ 🐍  Add a New Code Cell**    

1️⃣  Click **+ Code** in Jupyter Notebook to add a new code cell.  
2️⃣  Copy and paste the following code:  

🔗  [ChatGPT prompt to generate the code](https://chatgpt.com/s/t_691396e46f308191944d7ec0784b8512)  

3️⃣ Install dependencies:

```python

# Install PyTorch and Transformers in user space
!pip install --user --upgrade torch transformers

```

🔗  [ChatGPT prompt to generate the code](https://chatgpt.com/s/t_69139728152c8191b180c23ce178069c)  

4️⃣ Load GPT-2 and generate text:

```python

from transformers import pipeline

# Load GPT-2 text-generation pipeline
generator = pipeline("text-generation", model="gpt2")

# Define prompt
prompt = "Once upon a time, in a futuristic city,"

# Generate text
max_tokens = 50
output = generator(prompt, max_new_tokens=max_tokens, do_sample=True, temperature=0.8)

# Extract and print generated story
generated_story = output[0]['generated_text']
print("Generated Story:")
print(generated_story)

```

🔗  [ChatGPT explanation for the code](https://chatgpt.com/share/690db980-51b4-8010-b71d-b51dc8111271)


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

🔗  [ChatGPT prompt to generate the code](https://chatgpt.com/share/690da059-5f74-8010-b13d-6322a2ddc3f1)

3️⃣  Extract app names and format them into prompts:

```python

import pandas as pd

# Load dataset into DataFrame variable 'df'
df = pd.read_csv('~/playstore_data/Google-Playstore.csv')

# Extract non-null app names from the DataFrame
app_names = df['App Name'].dropna()

# Create prompts for text generation based on app names
app_descriptions = [f"{str(app)} is an app that " for app in app_names]

# Optional: print first 10 prompts to verify
print(app_descriptions[:10])  

```
🔗  [ChatGPT prompt to generate the code](https://chatgpt.com/s/t_691177a8f038819190e6ee7396e94c8d)  

4️⃣  Use GPT-2 to generate descriptions for each app:

```python

# Select first 10 app names to generate descriptions

selected_apps = app_descriptions[:10]  

# Set max tokens for generated descriptions

max_description_tokens = 50  

# Generate text for app descriptions

outputs = generator(selected_apps, max_new_tokens=max_description_tokens)  

```

🔗  [ChatGPT prompt to generate the code](https://chatgpt.com/s/t_691177d6ad9481919976a9af79103e3a)  

5️⃣  Print generated app descriptions:

```python

# Print generated descriptions for each app
print("Generated App Descriptions:")
for app, output in zip(df['App Name'][:10], outputs):
    generated_text = output[0]['generated_text']
    print(f"{app}: {generated_text}")  

```
🔗  [ChatGPT explanation for the code](https://chatgpt.com/share/690061c2-c3f4-8010-835e-4644c8e21ad8)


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