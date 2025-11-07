# 🚀✨ **PC: 📊 Visualize AI Data!** ✨🚀

## 🎯 **Goal**

📊 Learn how to **clean, analyze, and visualize** real-world datasets using Python tools like Pandas and Seaborn. No prior experience needed—just bring your **curiosity and creativity**! 🚀

---

## 📌 What You Will Learn 🧠💡

✅ What datasets are and why they matter 📂<br>
✅ How libraries help process and visualize data 🛠️<br>
✅ Loading and viewing data in Google Colab 🔍<br>
✅ Handling missing values and formatting datasets 🧹<br>
✅ Using statistics to understand datasets 📊<br>
✅ Organizing data for better insights 📈<br>
✅ Creating charts and graphs for analysis 🎨

---

## 📚 **1. Understanding Datasets 🤔**

### **What is a Dataset? 📂**

A **dataset** is a structured collection of information that AI models use to learn patterns and make predictions. Data can come in different formats, such as: 

📸 **Images** (e.g., photos of animals for recognition)  
📜 **Text** (e.g., social media posts for chatbots)  
📊 **Numbers** (e.g., weather reports for predictions)  
🎵 **Audio** (e.g., music for recommendations)  

💡 **Think:** Where else do you see AI using datasets in real life? 🤔💭

---

## 📚 **2. What Are Libraries? 🛠️**

A **library** is a collection of pre-written code that helps programmers complete tasks quickly. Instead of writing everything from scratch, libraries provide ready-made functions for handling data, creating graphs, and performing calculations.

### **Common Libraries for AI and Data Science**

📦 **Pandas** - Organizes and processes data (like tables in Excel).  
📊 **Seaborn** - Creates visually appealing charts.  
📉 **Matplotlib** - Makes customizable graphs and plots.  

Libraries save time and reduce errors by providing tested tools. 

💡 **Think:** How can these help in AI and data science? 🤔

---

## 🔍 **3. Hands-on: Exploring a Real Dataset**

### **Open Google Colab**

1️⃣ Open your browser and go to **[Open Google Colab](https://colab.research.google.com)**.  
🔹 Make sure you are signed into your Google account. You need a Google account to create and save notebooks.  
2️⃣ Click **+ New notebook**.

✅ If everything went well, you should see a blank Colab notebook, ready for action!


---

##  💾 **4. Loading the Dataset**

### **➕🐍 Add a New Code Cell**
 
1️⃣ Click **+ Code** in the top left to add a new code cell.\
2️⃣ Copy and paste the following code into the new code cell:

🔗 [ChatGPT prompt to generate the code](https://chatgpt.com/share/68ffae67-4a6c-8010-a86b-9ac81c602139)

```python
# Import the Pandas library to handle data
import pandas as pd  # Pandas helps us work with structured data like tables

# Create a simple dataset with missing values using a dictionary
# Each key (column name) has a list of values (rows of data)
data = pd.DataFrame({
    'Name': ['Alice', 'Bob', 'Charlie', 'David', 'Eve'],  # Names of students
    'Age': [25, 30, 35, None, 40],  # Age column, with one missing value (None)
    'Score': [90, 85, 88, 92, None]  # Score column, with one missing value (None)
})

# Display the dataset as a table
data
```

🔗 [ChatGPT explanation for the code](https://chatgpt.com/share/68fffea5-bf98-8010-ae7e-135fe28cfe7b)

3️⃣ **Click Run (▶) and check the output!** 

✅ A small table should pop up with some missing values (NaN)🎉


🎯Challenge: Modify the dataset by adding at least two more students with their Name, Age, and Score values.<br>
💡Extra Tip: Edit the `data = pd.DataFrame({...})` section and include new students.
###
---

## 🧹 **5. Cleaning the Data**

###  **➕🐍 Add a New Code Cell**

1️⃣ Click **+ Code** to add another code cell.\
2️⃣ Copy and paste the following code:

🔗 [ChatGPT prompt to generate the code](https://chatgpt.com/share/69071142-69fc-8010-949c-8e19878c2f98)

```python
# Replace missing numbers (NaN) with the average value of each column
data.fillna(data.mean(numeric_only=True), inplace=True)

# Show the updated table
data
```

🔗 [ChatGPT explanation for the code](https://chatgpt.com/share/690716e3-a224-8010-b29e-f0c707d2e404)

3️⃣ **Click Run (▶) and check the output.** 

✅ No more NaN values! Everything should now have a meaningful number🎉


---

## 📊 **6. Analyzing the Data**

###  **➕🐍 Add a New Code Cell**

1️⃣ Click **+ Code** to add another code cell.\
2️⃣ Copy and paste the following code:

🔗 [ChatGPT prompt to generate the code](https://chatgpt.com/share/690d05aa-bdc4-8010-b884-e2d838b19dac)

```python
# Show basic statistics about the dataset
data.describe()  # This provides mean, min, max, and other useful statistics
```
🔗 [ChatGPT explanation for the code](https://chatgpt.com/share/69071869-a268-8010-b60b-8a38ecbf723c)

3️⃣ **Click Run (▶) to check the output.**


✅ Expect to see a table with average, min, max, and other useful stats🎉

---

## 📊 **7. Sorting Data to Find Top Scores**

###  **➕🐍 Add a New Code Cell**

1️⃣ Click **+ Code** to add another code cell.\
2️⃣ Copy and paste the following code:

🔗 [ChatGPT prompt to generate the code](https://chatgpt.com/share/690001f6-158c-8010-99d3-7897e9c74154)

```python
# Sort students by their scores in descending order (highest first)
data.sort_values(by="Score", ascending=False)
```

🔗 [ChatGPT explanation for the code](https://chatgpt.com/share/69071995-ce80-8010-a0b4-99fea8d72092)

3️⃣ **Click Run (▶) to check the output**

✅ The student with the highest score should now be at the top🎉

---

## 🎨 **8. Visualizing Data**

### 📊 **Bar Chart: Comparing Scores**

###  **Step 1: ➕🐍 Add a New Code Cell**

1️⃣ Click **+ Code** to add another code cell.\
2️⃣ Copy and paste the following code:

🔗 [ChatGPT prompt to generate the code](https://chatgpt.com/share/69000345-0780-8010-8a89-9d12011b9d22)

```python
# Import visualization libraries
import seaborn as sns  # Seaborn helps us make graphs
import matplotlib.pyplot as plt  # Matplotlib is used for chart customization

# Create a bar chart of student scores
sns.set(style="whitegrid")
sns.barplot(x=data["Name"], y=data["Score"])  # Draw a bar chart comparing scores
plt.title("Student Scores")  # Add a title to the chart
plt.show()  # Show the graph
```

🔗 [ChatGPT explanation for the code](https://chatgpt.com/share/69071a70-ccd8-8010-97f3-2786543c2d47)

3️⃣ **Click Run (▶) and check the output.**

✅ A neat bar chart should appear, making score comparisons much easier🎉

<img src="https://github.com/user-attachments/assets/a74306fc-e4ab-4238-b3d4-08c5069c4e89" width="350">

## 📊 **Scatter Plot: Finding Patterns**

###  **Step 2: ➕🐍 Add a New Code Cell**

4️⃣ Click **+ Code** to add another code cell.\
5️⃣ Copy and paste the following code:

🔗 [ChatGPT prompt to generate the code](https://chatgpt.com/share/6900044d-2750-8010-9df7-45fc82731b78)

```python
# Import visualization libraries
import seaborn as sns  # Seaborn helps us make graphs
import matplotlib.pyplot as plt  # Matplotlib is used for chart customization

# Create a scatter plot for Age vs. Score

sns.scatterplot(x=data["Age"], y=data["Score"])  # Draw a scatter plot showing relationships
plt.title("Age vs. Score")  # Add a title to the chart
plt.show()  # Show the graph
```

🔗 [ChatGPT explanation for the code](https://chatgpt.com/share/690004f1-9e10-8010-8ac4-7a08af1aa31a)

6️⃣ **Click Run (▶) and check the output**

✅ A scatter plot should pop up, showing if older students tend to score higher🎉

<img src="https://github.com/user-attachments/assets/e11d1571-50bf-422a-a700-11286e630907" width="350">

---


## 🎯 9. Wrap-Up & Next Steps

🎉 Congratulations! You learned how to:

✅ Load a dataset 🔍📂<br>
✅ Clean missing values 🧹✨<br>
✅ Analyze data using basic statistics 📊<br>
✅ Create colorful visualizations 🎨<br>

🚀 Next Workshop: [🤖 Simple ML Model! ](https://github.com/DrAlzahrani/HPC-AI-Resources/wiki/personal-computer-simple-ml)

### 🔗 **Additional AI Resources** 📚   
- [Google Colab Guide](https://colab.research.google.com/)     
- [Python Introduction](https://www.w3schools.com/python/python_intro.asp) (Use only the two green buttons “Previous” and “Next” to navigate the tutorial and avoid ads.)<br>
- [W3Schools Data Science Introduction](https://www.w3schools.com/datascience/ds_introduction.asp)
- [Microsoft Foundations of data science for machine learning](https://learn.microsoft.com/en-us/training/paths/machine-learning-foundations-using-data-science/)

🎉 **You did it! Keep exploring AI, and see you at the next workshop!** 🚀

---

### 📝 Workshop Feedback Survey 

Thanks for completing this workshop!🎆

We'd love to hear what you think so we can make future workshops even better. 💡

📌 **[Survey link](https://docs.google.com/forms/d/e/1FAIpQLSfqnVP2EwGiwS1RLEvOUH8po0QTlQngSONuWELZ6d-YV5ulyg/viewform)**

---


