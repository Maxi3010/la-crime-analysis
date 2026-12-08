# 🚔 Los Angeles Crime Analysis — Data Exploration Project

**English** · [Deutsch](README.de.md)

This project analyzes crime incidents in Los Angeles using a modified LAPD dataset.  
The goal is to identify crime patterns, hotspots, and victim demographics so police resources can be allocated more effectively.  
The analysis includes temporal crime patterns, night crime locations, and victim age distribution.

---

## 🧰 Tech Stack

**Languages & Libraries**  
- Python  
- pandas  
- numpy  
- matplotlib  
- seaborn  

**Tools**  
- Jupyter Notebook  
- GitHub Workspace / VS Code  
- Git  

---

## ✨ Features

✔ Extracts the hour with the highest crime frequency  
✔ Identifies the area with the most night crimes (10 PM – 3:59 AM)  
✔ Groups victims into 7 age ranges and calculates the distribution  
✔ Performs EDA on the LAPD crime dataset  
✔ Cleans and preprocesses crime time and age fields  
✔ Includes interpretable summaries for each insight  

---

## 🔍 The Process

1. **Load and inspect the dataset**  
   Checked column types, missing values, overall structure, and samples.

2. **Clean & transform the data**  
   - Converted “TIME OCC” (HHMM) to an hour column  
   - Removed invalid age entries (0 or negative values)  
   - Created age bins for victims  

3. **Analyze crime patterns**  
   - Counted crime frequency per hour  
   - Identified the top night-crime area  
   - Calculated victim age group distribution  

4. **Results Computed**  
   - **Peak crime hour:** 12 (noon)  
   - **Night crime hotspot:** Central  
   - **Victim age distribution:**  
     - 0–17: 4,528  
     - 18–25: 28,291  
     - 26–34: 47,470  
     - 35–44: 42,157  
     - 45–54: 28,353  
     - 55–64: 20,169  
     - 65+: 14,747  

5. **Organized the project**  
   Created clean structure: notebook, CSV, requirements, README, gitignore.

---

## 🧠 What I Learned

- How to clean and transform time-based fields  
- How to perform categorical analysis (e.g., areas, age groups)  
- Using `value_counts()` and `idxmax()` for quick insights  
- How to structure a reproducible data project in GitHub  
- How to make clean visualizations and summaries  
- Better understanding of temporal crime patterns and urban crime behavior  

---

## ▶️ How to Run This Project

### 1. Clone the repository  
```bash
git clone https://github.com/Maxi3010/la-crime-analysis.git
cd la-crime-analysis
```
