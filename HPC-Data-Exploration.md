# 🚀✨ **HPC: 📊 Visualize AI Data!** ✨🚀

## 🎯 **Goal**

🚀 Learn to clean, analyze, and visualize real-world datasets on HPC using Python tools like Pandas, Seaborn, and Matplotlib. Gain hands-on experience in data preprocessing, chart creation, and result interpretation while working in JupyterLab. No prior experience needed—just bring your curiosity! 🌟

---
## 📌 **What You Will Learn 🧠💡**

✅ Access HPC Terminal via JupyterHub – Log in and navigate CSUSB HPC 🖥️<br>
✅ Install Dependencies and Download Dataset – Set up tools and fetch real-world data 📂🔍<br>
✅ Load and Clean the Dataset – Handle missing values and prepare data for analysis 🧹✨<br>
✅ Visualize Data with Charts – Create bar charts, scatter plots, and histograms 📊🎨<br>
✅ Save and Transfer Cleaned Data – Store processed data and download it locally 💾🔄<br>

---


## 🔍 **1: Access HPC Terminal via JupyterHub**

1️⃣ Go to [CSUSB HPC](https://csusb-hpc.nrp-nautilus.io/) if you're a student or teacher at CSUSB. If not, follow the steps here [Extra Steps to Connect to HPC](https://github.com/DrAlzahrani/HPC-AI-Resources/wiki/Extra-Steps-to-Connect-to-HPC)<br>
2️⃣ Click **CI Logon** to log in using your school account.<br>
3️⃣ Click Start My Server or Launch Server if prompted.<br>
⚠️ **Reminder**: If your server is still running from the last workshop, make sure to shut it down to adjust the HPC settings. Go to **File > Hub Control Panel > Stop Server** to properly shut it down.  
2️⃣ Under **Advanced Options**, set the following values:  

- **GPUs**: 2

- **GPU Type**: Any (default)

- **Cores**: 4 (default)

- **RAM**: 16 GB (default)

3️⃣ Under **Image**, select:

✅ Stack Datascience<br>

4️⃣ Start Your Server 🚀
Click **Start** to launch your Jupyter environment.

Once it loads, you’ll see **JupyterLab** — you’re ready to begin! 🎉

---

## 💻 **2. Install Dependencies, Setup Kaggle, and Download Dataset**

### 📝 **Open Terminal in JupyterLab**
1️⃣ In the JupyterLab menu bar, go to **File → New → Terminal** to open a command-line window. <br> 
2️⃣ Copy the commands below **all at once** and paste them into the terminal, then press **Enter** to run them.<br>

🔗 [ChatGPT prompt to generate the code](https://chatgpt.com/share/68ffb3d2-0b20-8010-a514-cb463396a2b8)

```bash
# Install essential Python libraries for data analysis and visualization
pip install --user pandas seaborn matplotlib 

# Create a dataset storage directory
mkdir -p ~/playstore_data && cd ~/playstore_data

# Download Kaggle dataset
curl -L -o google-playstore-apps.zip \
  https://www.kaggle.com/api/v1/datasets/download/gauthamp10/google-playstore-apps

# Unzip dataset
unzip google-playstore-apps.zip

# List extracted files
ls -lh
```

💡 **Tip:**
If you see a prompt like:  
**replace Google-Playstore.csv? [y]es, [n]o, [A]ll, [N]one, [r]ename:**  
Type y to overwrite the file, or n to skip if you don’t want to replace it.  

🔗 [ChatGPT explanation for the code](https://chatgpt.com/share/68fff499-9dfc-8010-84a8-058f5eadaac4)

3️⃣ **Click Enter and check the output.**

✅ Dependencies installed, Kaggle configured, and dataset downloaded successfully! 🎉

---


## 💾 **3: Load the Dataset into Jupyter Notebook**

### **📂 Step 1: Open the Dataset Folder**
1️⃣ In JupyterLab, navigate to the **/playstore_data/** folder.<br>
2️⃣ Inside the folder, create a new **Python 3 (ipykernel)** notebook.  

### **📂 Step 2: Add the Code to a Cell**
1️⃣ In the first cell of your new notebook, paste the code below.<br>
2️⃣ Run the cell by pressing **Shift + Enter** or Click **Run** (▶)<br>

🔗 [ChatGPT prompt to generate the code](https://chatgpt.com/s/t_69112e941790819180ec3f09f1d00d5f)

```python
import pandas as pd  # Pandas helps us handle structured data

# Load the Google Playstore dataset into a DataFrame
playstore_df = pd.read_csv("~/playstore_data/Google-Playstore.csv")

# Display the first few rows of the dataset
playstore_df.head()
```

🔗 [ChatGPT explanation for the code](https://chatgpt.com/share/68fff4fa-0b88-8010-b5bd-9bde6c2bd9fa)

3️⃣ **Click Run (▶) and check the output.**

✅ You should now see your dataset displayed! 🎉



---

## 🧹 **4. Cleaning the Data**

### **➕🐍 Add a New Code Cell**     
                         
1️⃣ Click **+ Code** in the top left to add a new code cell.        
2️⃣ Copy and paste the following into the new code cell.   

🔗 [ChatGPT prompt to generate the code](https://chatgpt.com/s/t_69112eed4180819197ac2f46055560a3)

```python
# Check for missing values
playstore_df.isnull().sum()  # Shows count of missing values per column

# Remove missing values and duplicates
playstore_df.dropna(inplace=True)  # Remove rows with missing values
playstore_df.drop_duplicates(inplace=True)  # Remove duplicate rows

# Display cleaned dataset
playstore_df.head()  # Show cleaned data table

# Check all columns
playstore_df.columns  # Display column names in a readable format
```

🔗 [ChatGPT explanation for the code](https://chatgpt.com/share/68fff54d-6e98-8010-bc53-36b4370c56e6)

3️⃣ **Click Run (▶) and check the output.**

✅ No more missing values! Everything is clean and ready for analysis.🎉

---

## 🎨  **5: Data Visualization**

### 📊 **Bar Chart: Trending Video Categories**

### **Step 1: ➕🐍 Add a New Code Cell**

1️⃣ Click **+ Code** in Jupyter Notebook to add a new code cell.  
2️⃣ Copy and paste the following code:  

🔗 [ChatGPT prompt to generate the code](https://chatgpt.com/s/t_69112fc000008191bfc378f44de19d89)

```python
import matplotlib.pyplot as plt  # Import Matplotlib for creating plots
import seaborn as sns  # Import Seaborn for advanced data visualization

# Set the figure size for better readability
plt.figure(figsize=(12, 8))
# Create a count plot to visualize the number of apps in each category
# `order` ensures that categories are displayed in descending order based on frequency
sns.countplot(y=playstore_df["Category"], order=playstore_df["Category"].value_counts().index)
# Set the title of the plot to describe the visualization
plt.title("Most Common App Categories")  
# Label the x-axis as "Count" to indicate the number of apps in each category
plt.xlabel("Count")  
# Label the y-axis as "Category" to show different app categories
plt.ylabel("Category")  
# Display the plot
plt.show()
```  


🔗 [ChatGPT explanation for the code](https://chatgpt.com/share/68fff59d-9b1c-8010-98f1-0c510d9ad3c9)



3️⃣ **Click Run (▶) and check the output.**

✅ This will show the distribution of trending videos across different categories🎉

<img src="https://github.com/user-attachments/assets/f1b02bca-fee0-474e-8e44-d92fe9586a74" width="500">

🎯 **Challenge:** Change the bar chart so it shows **Content Rating** on the y-axis instead of **Category**.  

💡 **Tip:** In the `sns.countplot` line, replace `y=playstore_df["Category"]` with `y=playstore_df["Content Rating"]`.  


### 📊 **Scatter Plot: App Ratings vs. Number of Ratings**

### **Step 2: ➕🐍 Add a New Code Cell**

1️⃣ Click **+ Code** in Jupyter Notebook to add a new code cell.  
2️⃣ Copy and paste the following code:  

🔗 [ChatGPT prompt to generate the code](https://chatgpt.com/share/68ffb5d2-5a98-8010-b705-c394bcc3f68f)

```python
# Set the figure size to improve readability
plt.figure(figsize=(10, 5))
# Create a scatter plot showing the relationship between the number of ratings and the app rating
sns.scatterplot(x=playstore_df["Rating Count"], y=playstore_df["Rating"])
# Set the x-axis label to indicate the number of ratings an app has received
plt.xlabel("Number of Ratings")  
# Set the y-axis label to indicate the app's rating score
plt.ylabel("App Rating")  
# Set the title to provide context about the visualization
plt.title("Ratings vs. Rating Count")  
# Display the plot
plt.show()

```

🔗 [ChatGPT explanation for the code](https://chatgpt.com/share/68fff611-bb60-8010-be47-cfffebc80045)

3️⃣ **Click Run (▶) and check the output.**

✅ A dynamic scatter plot appears, revealing app rating trends! 🎉

<img src="https://github.com/user-attachments/assets/2d168f74-9db8-4acd-b07b-594f16a784ac" width="500">

### 📊 **Histogram: App Ratings**

### **Step 3: ➕🐍 Add a New Code Cell**

1️⃣ Click **+ Code** in Jupyter Notebook to add a new code cell.  
2️⃣ Copy and paste the following code:  

🔗 [ChatGPT prompt to generate the code](https://chatgpt.com/s/t_69112f70ca808191babf3c971789a307)

```python
# Create a histogram of app ratings
plt.figure(figsize=(12, 6))  # Set plot size
sns.histplot(playstore_df["Rating"], bins=30, kde=True)  # Histogram with distribution line
plt.title("Distribution of App Ratings")  # Chart title
plt.xlabel("Rating")  # Label for X-axis
plt.ylabel("Frequency")  # Label for Y-axis
plt.show()  # Display the plot
```

🔗 [ChatGPT explanation for the code](https://chatgpt.com/share/68fff67f-e09c-8010-bc99-c48c3e211384)

3️⃣ **Click Run (▶) and check the output.**

✅ A colorful histogram appears, showing app rating trends! 🎉

<img src="https://github.com/user-attachments/assets/49801895-3673-4c37-80f7-5a11123f975b" width="500">

---

## 💾 **6: Save and Transfer Cleaned Data**

### **Step 1: Save the Cleaned Dataset on HPC**

### **➕🐍 Add a New Code Cell**          
1️⃣ Click **+ Code** in Jupyter Notebook to add a new code cell.  
2️⃣ Copy and paste the following code:  

🔗 [ChatGPT prompt to generate the code](https://chatgpt.com/s/t_69113059849081919321a746d605687f)

```python
import os
os.makedirs(os.path.expanduser("~/playstore_data"), exist_ok=True)
playstore_df.to_csv(os.path.expanduser("~/playstore_data/cleaned_playstore_data.csv"), index=False)
```

🔗 [ChatGPT explanation for the code](https://chatgpt.com/share/68fff6c8-e668-8010-a0b8-272154661db3)

3️⃣ **Click Run (▶) and check the output.**


✅ The cleaned dataset is now saved on HPC🎉

### **Step 2: Download Data to Your Local Machine via JupyterLab**

1️⃣ Open JupyterLab in your browser.<br>
2️⃣ Navigate to the folder **`playstore_data`** where your cleaned dataset is stored.<br>
3️⃣ Right-click on **`cleaned_playstore_data.csv`** and select **Download**.<br>
4️⃣ The file will be saved to your local computer.<br>
✅ Now you have the cleaned dataset on your local machine! 🎉<br>

---

## 🎯 **7. Wrap-Up & Next Steps**

🎉 Congratulations! You learned how to:

✅ Access CSUSB HPC & JupyterLab 🖥️  
✅ Download and load real-world datasets 🔍📂  
✅ Clean missing values and preprocess data 🧹✨  
✅ Analyze and visualize data with Python 📊🎨  
✅ Save and transfer your work from HPC 🚀  

🚀 **Next Workshop: [🤖 Simple ML Model](https://github.com/DrAlzahrani/HPC-AI-Resources/wiki/hpc-simple-ml)**  

### 🔗 Additional AI & HPC Resources 📚   

- [Project Jupyter Documentation](https://docs.jupyter.org/en/latest/)     
- [Python Introduction](https://www.w3schools.com/python/python_intro.asp) (Use only the two green buttons “Previous” and “Next” to navigate the tutorial and avoid ads.)<br>      
- [Get started with Microsoft data analytics](https://learn.microsoft.com/en-us/training/paths/data-analytics-microsoft/) 
- [ACCESS CI](https://access-ci.org/get-started/for-educators/) (Free access to HPC for all using the Advanced Cyberinfrastructure Coordination Ecosystem: Services & Support (ACCESS) U.S. government program)

🎉 **You did it! Keep exploring AI, and see you at the next workshop!** 🚀

---

### 📝 Workshop Feedback Survey 

Thanks for completing this workshop!🎆

We'd love to hear what you think so we can make future workshops even better. 💡

📌 **[Survey link](https://docs.google.com/forms/d/e/1FAIpQLSfqnVP2EwGiwS1RLEvOUH8po0QTlQngSONuWELZ6d-YV5ulyg/viewform)**

---



