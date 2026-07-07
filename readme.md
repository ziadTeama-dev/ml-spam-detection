# 📧 Spam / Fraud Detection using Machine Learning  

## 📖 Project Overview  
This project is a **text classification** task where the goal is to detect whether an SMS message is **Spam** or **Ham (Not Spam)**.  
We applied **Machine Learning** techniques on a real dataset (`spam.csv`) and achieved high accuracy using **Logistic Regression**.  

---

## 🔄 Data Science Life Cycle Applied  
1. **Business Understanding** → Detect fraudulent/spam SMS messages.  
2. **Data Collection** → Dataset: `spam.csv`.  
3. **Data Cleaning & Preprocessing**  
   - Removed special characters, numbers, and punctuation.  
   - Converted text to lowercase.  
   - Removed stopwords (optional).  
4. **Exploratory Data Analysis (EDA)**  
   - Visualized most frequent words using **WordCloud**.  
   - Analyzed class distribution (**Ham > Spam**).  
5. **Feature Engineering**  
   - Applied **TF-IDF Vectorization** to convert text into numerical features.  
6. **Modeling**  
   - Tried **KNN** (lower recall on spam).  
   - Final Model: **Logistic Regression** → best balance between Precision & Recall.  
7. **Evaluation**  
   - Metrics used: **Accuracy, Precision, Recall, F1-score**.  
   - Visualized results using **Confusion Matrix**.  

---

## 📊 Results  
- **Logistic Regression Performance**:  
  - Accuracy: **97%**  
  - Precision (Ham/Spam): `[0.98, 0.89]`  
  - Recall (Ham/Spam): `[0.98, 0.87]`  
  - F1-score: ~**0.93** for spam  

### Confusion Matrix:
|               | Predicted Ham | Predicted Spam |
|---------------|--------------|----------------|
| **Actual Ham** | 950          | 15             |
| **Actual Spam**| 19           | 131            |

✅ Model is very strong overall, but still misses a small portion of spam messages (FN = 19).  

---

## 🛠️ requirement  
- ['requirement'](requirement.txt)
- for install **(pip install -r requirements.txt)**

---
## 📊visuzlization
- [spam vs ham](images/spam_vs_ham.png)
- [word_cloud](images/word_cloud.png)
- [Y_pred vs Y_test](images/confusion_mat.png)

---
## 🔮 For better prediction in future
-using pretrained model like **Bert**
-have more spam sms to generalize better

## 📂 Project Structure
📦 spam detection
┣ 📜 spam_detection.ipynb # Main notebook with full pipeline
┣ 📜 README.md # Project description
┣ 📜 requirement.txt # library needed
┣ 📂 images/ # Visualization screenshots




