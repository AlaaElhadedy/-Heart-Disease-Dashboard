# ❤️ Heart Disease Dashboard

![Dashboard](https://heart-dashboard-ten.vercel.app)

## 🔗 Live Demo
👉 [افتح الداش بورد هنا](https://heart-dashboard-ten.vercel.app)

## 📌 عن المشروع
مشروع Data Science كامل لتحليل وتوقع أمراض القلب باستخدام بيانات 1025 حالة طبية حقيقية.

## 🎯 المشكلة
أمراض القلب من أكتر أسباب الوفاة في العالم. المشروع ده بيحاول يتوقع مين اللي عنده خطر إصابة بأمراض القلب بناءً على بياناته الطبية.

## 🛠️ التقنيات المستخدمة
- 🐍 Python (Pandas, NumPy, Scikit-Learn)
- ⚖️ Imbalanced-Learn (SMOTE)
- ⚛️ React & Recharts
- 🌐 Vercel

## 📊 مراحل المشروع
### 1️⃣ Data Cleaning
- كشف ومعالجة القيم الشاذة بـ IQR
- معالجة البيانات غير المتوازنة بـ SMOTE

### 2️⃣ Machine Learning
- Logistic Regression
- Random Forest ✅ أفضل نموذج بدقة 88%

### 3️⃣ Dashboard
- 7 رسوم بيانية تفاعلية
- فلاتر على الداتا
- صفحة Prediction
- Dark/Light Mode
- Export PDF
- Mobile Responsive

## 📈 النتائج
- أهم عامل في التوقع: **نوع الألم في الصدر**
- نبضات القلب العالية مؤشر على السلامة
- الذكور أكتر إصابة من الإناث

## 📁 محتوى الـ Repository
- `heart_analysis.ipynb` — كود الـ Data Science كامل
- `heart_clean.csv` — الداتا بعد التنظيف
- `heart_feature_importance.csv` — أهمية العوامل
- `heart_model_results.csv` — نتائج النماذج
