# 🌌 Astronomical Object Classification
## Classifying Stars, Galaxies, and Quasars using Machine Learning

This project builds a **machine learning model to classify astronomical objects** based on observational data collected from large sky surveys. The system analyzes measurements such as **brightness across different spectral bands and redshift values** to determine whether an observed object is a **star, galaxy, or quasar**.

The dataset used in this project is derived from observations made by the Sloan Digital Sky Survey (SDSS). Modern sky surveys collect massive amounts of data about celestial objects, and machine learning techniques can help automatically classify these objects by identifying patterns within the data.

---

## 🛰️ Understanding Astronomical Object Classification

Astronomical surveys capture detailed measurements of objects in the universe. These measurements include brightness values across different wavelengths of light, spatial coordinates in the sky, and redshift values that indicate how far an object is from Earth.

Different types of celestial objects exhibit distinct observational properties. **Stars** are luminous spheres of plasma that emit light due to nuclear fusion. **Galaxies** are massive systems consisting of billions of stars along with gas, dust, and dark matter. **Quasars (QSO)** are extremely bright and distant objects powered by supermassive black holes at the centers of galaxies.

Although these objects differ physically, the differences are not always obvious from raw measurements alone. Machine learning models can analyze large datasets of observational features and learn the patterns that distinguish these object types. Once trained, the model can classify new astronomical observations automatically.

---

## 📂 Project Structure

```text
Astronomical-Object-Classification/
│
├── data/
│   └── star_classification.csv
│
├── notebooks/
│   └── astronomical_object_classification.ipynb
│
├── models/
│   └── astronomical_object_classifier.pkl
│
├── output/
│   ├── Astronomical_Object_Distribution.png
│   ├── Confusion_Matrix.png
│   ├── Feature_Correlation_Heatmap.png
│   ├── Feature_Importance.png
│   ├── Photometric_Feature_Distribution.png
│   └── Redshift_Distribution.png
│
├── requirements.txt
└── README.md
```

---

## 📊 Dataset Information

The dataset used in this project is the **Stellar Classification Dataset (SDSS17)** which contains **100,000 observations of celestial objects** collected from the Sloan Digital Sky Survey.

Each row in the dataset represents a single astronomical object, while the columns contain measurements describing the physical and observational properties of that object.

Important features in the dataset include brightness values measured in five different spectral bands:

- **u**
- **g**
- **r**
- **i**
- **z**

These values represent how bright an object appears in different wavelengths of light. Additional features include **alpha and delta**, which represent spatial coordinates of the object in the sky, and **redshift**, which provides information about the distance of the object from Earth.

The dataset also contains a **class** column that labels each object as **STAR**, **GALAXY**, or **QSO (quasar)**. These labels are converted into numerical form before training the machine learning model.

---

## ⚙️ Technologies Used

This project was implemented using **Python** and several popular data science libraries.

**Programming Language**

- Python

**Libraries**

- Pandas for data manipulation and analysis  
- NumPy for numerical computations  
- Matplotlib for plotting graphs and visualizations  
- Seaborn for statistical data visualization  
- Scikit-learn for machine learning algorithms and evaluation metrics  
- Joblib for saving and loading trained machine learning models  

The entire project was developed using **Jupyter Notebook**, which allows step-by-step data analysis, visualization, and model development.

---

## 🧠 Machine Learning Pipeline

The project follows a structured machine learning workflow beginning with data exploration and ending with model evaluation.

First, the dataset is loaded and explored to understand its structure and features. Exploratory Data Analysis (EDA) is performed to study the distribution of astronomical object classes and the relationships between different observational measurements. Visualizations such as class distribution charts, correlation heatmaps, and feature distribution plots help reveal patterns within the dataset.

Next, the dataset is preprocessed. Identifier columns that do not contribute to the classification task are removed, and the target labels are encoded into numerical values so that they can be processed by machine learning algorithms.

The dataset is then divided into **training and testing sets**. The training data is used to teach the model to recognize patterns in the observational features, while the testing data is used to evaluate how well the model performs on unseen data.

A **Random Forest Classifier** is used for the classification task. This algorithm builds multiple decision trees and combines their predictions to produce more accurate and stable results.

---

## 📈 Model Performance

The trained machine learning model performs well in identifying astronomical objects.

After training and evaluation, the model achieved an **accuracy of approximately 97%** on the testing dataset. The **precision score reached around 98%**, which indicates that the model predictions are highly reliable when classifying stars, galaxies, and quasars.

To evaluate the model's performance, several metrics were used including **accuracy, precision, recall, and F1-score**. A **confusion matrix** was also generated to visualize the number of correct and incorrect predictions made by the classifier.

These evaluation techniques help provide a deeper understanding of how well the model distinguishes between different astronomical object types.

---

## 📊 Visualizations

Several visualizations were created during the analysis to better understand both the dataset and the behavior of the model.

Charts showing the **distribution of astronomical object classes** were used to observe how many stars, galaxies, and quasars are present in the dataset. A **correlation heatmap** was generated to identify relationships between numerical features such as brightness measurements and redshift values.

Additional visualizations include a **confusion matrix heatmap** to illustrate model performance and a **feature importance plot** showing which observational features contribute the most to the classification results.

---

## 💾 Saved Models

The trained machine learning model is saved in the **models** directory.

The file **astronomical_object_classifier.pkl** contains the trained Random Forest classifier. Saving the model allows predictions to be made on new astronomical observations without needing to retrain the model each time.

---
## 👩‍💻 Author

**Garima Joshi**

Machine Learning & Data Science Enthusiast

---
⭐ If you found this project useful, consider **starring the repository**.
