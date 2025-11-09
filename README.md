# 🤖 AI-Based Product Recommendation System

## 🧩 Overview
A **Java-based product recommendation system** built with **Apache Mahout** and **Collaborative Filtering**.  
This project analyzes user-item rating data to generate personalized product recommendations using **Machine Learning** techniques — implemented through **Apache Mahout’s Recommender API**.

---

## 💻 Technologies Used
- Core Java (File I/O, Collections, Exception Handling)
- Apache Mahout (User-Based Collaborative Filtering)
- Maven (Dependency Management)
- Eclipse IDE for Java Developers
- OOP Design Principles

---

## ⚙️ Dependencies (Managed via Maven)
This project uses **Maven** to handle all required libraries automatically.  

### 🧩 Key Maven Dependencies
| Library | Purpose |
|----------|----------|
| `mahout-core` | Recommender algorithms and data model handling |
| `commons-lang`, `commons-io`, `commons-math3` | Utility and math libraries |
| `guava` | Google’s core utilities for Java |
| `slf4j-api` & `log4j` | Logging frameworks |
| `junit` | Unit testing |

These dependencies are automatically installed using Maven via the provided `pom.xml`.

---

## 🪜 Step-by-Step Setup (Eclipse + Maven)

### 🔹 Step 1: Install Prerequisites
1. Install **Java JDK 8 or higher** → [Download JDK](https://www.oracle.com/java/technologies/downloads/)  
2. Install **Eclipse IDE for Java Developers** → [Download Eclipse](https://www.eclipse.org/downloads/)  
3. During installation, ensure Eclipse has the **Maven plugin** (usually included by default).

---

### 🔹 Step 2: Import the Project into Eclipse
1. Open Eclipse → Go to **File → Import → Maven → Existing Maven Project**.  
2. Select your project folder (`AI-Recommendation-System`).  
3. Click **Finish** — Eclipse will automatically download all required dependencies.

---

### 🔹 Step 3: Verify Maven Dependencies
1. Wait for Eclipse to finish building the project.  
2. Open the `pom.xml` → check the “Dependencies” tab to ensure all JARs are resolved.  
3. If prompted, right-click the project → **Maven → Update Project → OK**.

---

### 🔹 Step 4: Prepare Data Folder
Create a folder named `data/` inside the project root and add:

#### 📊 `data.csv`
1,101,4.5
1,102,2.0
1,105,4.7
1,106,4.8
2,101,3.0
2,103,5.0
2,109,3.8
2,110,4.5
3,102,4.0
3,103,3.5
3,108,4.2
3,105,3.8
4,101,4.0
4,104,5.0
4,106,4.5
5,105,4.2
5,108,4.8
5,109,4.1
6,103,4.3
6,109,4.1
6,110,4.4
7,104,3.5
7,101,4.7
7,102,4.1
7,108,4.2
#### 👤 `users.csv`
1,Pranay
2,Ravi
3,Kavya
4,Shruti
5,Anjali
6,Amit
7,Neha

shell
Copy code

#### 🛍️ `items.csv`
101,Laptop
102,Smartphone
103,Tablet
104,Headphones
105,Smartwatch
106,Camera
107,Keyboard
108,Monitor
109,Mouse
110,Power Bank

yaml
Copy code

---

### ▶️ Step 5: Run the Project
1. Open the file `App.java` inside `com.recommendation` package.  
2. Right-click → **Run As → Java Application**.  
3. When prompted, enter a **User ID (1–7)**.  
4. The system will display **top 3 product recommendations** for that user.

---

### 💡 Example Output
====================================
🤖 AI-BASED PRODUCT RECOMMENDER
Enter User ID (1–7): 2

==========================================
💡 Recommendations for Ravi (User ID: 2)
👉 Smartwatch ⭐ 4.75
👉 Laptop ⭐ 4.30
👉 Headphones ⭐ 3.90
