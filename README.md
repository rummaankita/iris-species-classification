# 🌸 Iris Species Classification using Machine Learning

A machine learning project that performs exploratory data analysis (EDA) and builds a classification
model to predict the species of an Iris flower (*Setosa*, *Versicolor*, or *Virginica*) based on its
sepal and petal measurements.

## 📊 Dataset

The [Iris dataset](https://www.kaggle.com/datasets/uciml/iris) contains 150 samples with 4 numeric
features and 1 categorical target:

| Feature | Description |
|---|---|
| SepalLengthCm | Sepal length in centimeters |
| SepalWidthCm | Sepal width in centimeters |
| PetalLengthCm | Petal length in centimeters |
| PetalWidthCm | Petal width in centimeters |
| Species | Target class: Iris-setosa, Iris-versicolor, Iris-virginica |

## 🔍 Project Workflow

1. **Exploratory Data Analysis (EDA)**
   - Loaded and inspected the dataset (`.info()`, shape, dtypes)
   - Checked for missing values
   - Generated summary statistics (`.describe()`)
   - Created 6 visualizations: count plot, pairplot, correlation heatmap, boxplots, violin plot, and
     a petal length vs. width scatter plot
2. **Data Preprocessing**
   - Label-encoded the target species column
   - Split data into training (80%) and test (20%) sets
3. **Model Building**
   - Trained a **Random Forest Classifier** (`scikit-learn`)
4. **Model Evaluation**
   - Accuracy Score
   - Confusion Matrix
   - Classification Report (precision, recall, F1-score)
   - Feature importance analysis

## 📈 Results

The Random Forest model achieves high accuracy (typically 95–100%) on the held-out test set, with
petal length and petal width identified as the most important predictive features.

## 🛠️ Tech Stack

- Python 3
- pandas, numpy
- matplotlib, seaborn
- scikit-learn

## 🚀 How to Run

1. Clone this repository:
   ```bash
   git clone https://github.com/<your-username>/iris-species-classification.git
   cd iris-species-classification
   ```
2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
3. Launch Jupyter and open the notebook:
   ```bash
   jupyter notebook Iris_Classification.ipynb
   ```

## 📁 Repository Structure

```
├── Iris_Classification.ipynb   # Main notebook: EDA, modeling, evaluation
├── README.md                   # Project documentation
└── requirements.txt            # Python dependencies
```

## 🔗 Links

- **Kaggle Profile:** _add your link here_
- **Kaggle Notebook:** _add your link here_
- **GitHub Repository:** _add your link here_

## 📄 License

This project is open-sourced for educational purposes.
