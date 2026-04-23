# 🎬 IMDB Top 1000 Movie Analysis  
**Mengungkap Faktor Penentu Rating & Revenue Film**

## 👤 Author  
**Mark Bill Gates Siallagan**  
Data Analyst (Entry Level)  

---

## 📌 Project Overview  
Project ini merupakan analisis data end-to-end untuk memahami faktor utama yang mempengaruhi performa film, baik dari sisi **IMDB Rating (kualitas)** maupun **Gross Revenue (pendapatan)**.

Analisis dilakukan menggunakan pendekatan:
- Exploratory Data Analysis (EDA)
- Bivariate Analysis
- Data Visualization
- Insight-driven storytelling

---

## 🎯 Business Problem  
Apakah film dengan kualitas tinggi (rating tinggi) selalu menghasilkan pendapatan besar?  
Jika tidak, faktor apa yang sebenarnya mendorong kesuksesan finansial sebuah film?

---

## 🧠 Objective  
- Mengidentifikasi faktor yang mempengaruhi rating film  
- Menganalisis driver utama gross revenue  
- Menentukan karakteristik film dengan performa terbaik  
- Memberikan insight berbasis data untuk pengambilan keputusan bisnis  

---

## 📂 Dataset Information  
- Source: IMDb Top 1000 Movies  
- Jumlah data: 999 film  
- Tipe data: Numerical & Categorical  

### Fitur utama:
- IMDB Rating  
- Gross Revenue  
- Genre  
- Released Year  
- Runtime  
- No of Votes  
- Director & Cast  

---

## 🔍 Analytical Approach  

### 1. Data Cleaning
- Handling missing values pada kolom Gross  
- Konversi tipe data  
- Feature engineering (Decade, grouping)

### 2. Exploratory Data Analysis (EDA)
- Distribusi rating & revenue  
- Analisis tren berdasarkan waktu (decade)  
- Identifikasi film top & low performers  

### 3. Bivariate Analysis
- Genre vs Revenue  
- Votes vs Rating  
- Rating vs Gross  

### 4. Insight Extraction
- Agregasi (mean, median)  
- Visualisasi data  
- Interpretasi berbasis business context  

---

## 📊 Key Insights  

### ⭐ Rating Tinggi ≠ Revenue Tinggi
Film dengan rating tinggi tidak selalu menghasilkan pendapatan besar.  
Film indie cenderung memiliki rating tinggi tetapi revenue rendah.  

**Implikasi:**  
Kualitas bukan satu-satunya faktor kesuksesan finansial.

---

### 💰 Revenue Didominasi Film Blockbuster
Film dengan revenue tinggi umumnya berasal dari franchise besar dan produksi skala besar.  

**Implikasi:**  
Brand, marketing, dan distribusi sangat berpengaruh.

---

### 🎭 Genre Paling Menguntungkan
Genre dengan performa revenue tertinggi:
- Family  
- Action  
- Animation  

**Implikasi:**  
Genre dengan target audiens luas memiliki potensi pendapatan lebih besar.

---

### 📅 Rating Stabil di Berbagai Dekade
Mayoritas film memiliki rating di kisaran 7.5 – 8.5.  
Rating di atas 9 sangat jarang.  

**Implikasi:**  
Mencapai kualitas yang sangat tinggi sangat sulit secara konsisten.

---

### 📈 Popularitas Mempengaruhi Rating
Film dengan jumlah vote tinggi cenderung memiliki rating tinggi.  

**Implikasi:**  
Exposure dan popularitas meningkatkan persepsi kualitas film.

---

## 🧩 Business Recommendation  

### 🎯 Production House
- Fokus pada genre dengan market luas (Action, Family)  
- Kombinasikan kualitas cerita dengan strategi distribusi  

### 💼 Investor
- Jangan hanya melihat rating  
- Pertimbangkan genre, skala produksi, dan potensi market  

### 📢 Marketing Team
- Tingkatkan exposure untuk meningkatkan engagement & votes  

---

## 🛠️ Tools & Technologies  
- Python (Pandas, NumPy)  
- Matplotlib & Seaborn  
- Jupyter Notebook  
- PowerPoint  

---

## 📁 Project Structure  
├── imdb_top_1000_clean.csv # Dataset
├── P1M2_Mark_Bill_EDA.ipynb # Notebook analysis
├── Top IMDB Presentation.pptx # Presentation
└── README.md # Documentation


---

## 🚀 Highlight Value (Untuk Recruiter)  
- End-to-end data analysis (cleaning → insight)  
- Business-oriented thinking  
- Data storytelling yang terstruktur  
- Insight yang actionable untuk decision making  

---

## 📌 Next Improvement  
- Predictive modeling (Revenue Prediction)  
- Feature engineering (actor & director impact)  
- Dashboard interaktif (Power BI / Tableau)  