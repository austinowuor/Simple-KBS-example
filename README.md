# 🧠 Simple Knowledge-Based System (KBS)
### 📓 Jupyter Notebook | 🐍 Python

---

## 🚀 Overview
This project demonstrates a **basic Knowledge-Based System (KBS)** built in **Python using Jupyter Notebook**.

A KBS works by storing **facts** 🧾 and **rules** 📐, then applying **logical reasoning** to infer new knowledge automatically.  
This example uses **forward chaining**.

---

## 📂 Project Structure
kbs-example/
├── simple_kbs.ipynb
└── README.md

yaml
Copy code

---

## 🛠️ Tools Used
- 🐍 Python 3  
- 📓 Jupyter Notebook  
- 🌱 Git & GitHub  

---

## 🧩 Key Concepts

### 🧾 Facts
Statements known to be true:
- `It is raining`
- `The ground is wet`

---

### 📐 Rules
Logical conditions that infer new facts:

> IF a condition is true  
> THEN a conclusion is added

Example:
IF it is raining
THEN the ground is wet

yaml
Copy code

---

### 🔄 Inference Engine
- Checks all rules
- Matches them against existing facts
- Adds new facts automatically  
➡️ This is called **forward chaining**

---

## ⚙️ How It Works (Quick)
1. Add facts ➕  
2. Add rules 🧠  
3. Run inference 🔍  
4. New facts are generated ✨  

---

## 🧪 Example Reasoning
- Fact: `It is raining`
- Inferred: `The ground is wet`
- Next inference: `The grass is green`

---

## ▶️ How to Run
```bash
jupyter notebook
Open simple_kbs.ipynb

Restart kernel

Run all cells top → bottom

📌 Before Pushing to GitHub
✔ Restart kernel
✔ Run all cells
✔ Save notebook
✔ Outputs visible

Ignore:

Copy code
.ipynb_checkpoints/
🎯 Learning Outcomes
By the end, students can:

Explain what a KBS is

Differentiate facts vs rules

Describe forward chaining

Publish Jupyter work on GitHub

⚠️ Limitations
Simple text-based facts

No rule priority

For learning only

🌱 Possible Extensions
More rules & facts

Backward chaining

Structured facts


📄 License
📚 Educational use only
