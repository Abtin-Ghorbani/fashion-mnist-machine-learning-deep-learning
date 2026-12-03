# Fashion Image Classification Using Machine Learning and Deep Learning

## About the Project

This project was completed as part of the Applied AI module at Nottingham Trent University.

The aim was to classify clothing images from the Fashion-MNIST dataset and compare different machine learning and deep learning models. I also tested clustering methods to see how well they could group similar clothing images without using their labels.

## Dataset

The project uses the Fashion-MNIST dataset, which contains 70,000 greyscale images of clothing items.

- 60,000 training images
- 10,000 test images
- Image size: 28 × 28 pixels
- 10 clothing categories

The dataset is available on [Kaggle](https://www.kaggle.com/datasets/zalando-research/fashionmnist).

## What I Worked On

The project covers several parts:

**1. Data Analysis and Preparation**
- Explored the dataset and checked the class distribution.
- Normalised the image data.
- Used plots to look at pixel values and image patterns.

**2. Machine Learning Models**
- Built and tested a Multi-Layer Perceptron (MLP).
- Used GridSearchCV to find better MLP settings.
- Trained Random Forest, Voting Classifier and XGBoost models.
- Compared their results.

**3. Deep Learning Models**
- Built a basic CNN model.
- Tested a deeper CNN model.
- Tried MobileNetV2 for image classification.

**4. Clustering and Unsupervised Learning**
- Applied K-Means to the image data.
- Used PCA before K-Means.
- Trained an Autoencoder and used its features for clustering.
- Compared the clustering results.

## Model Results

Some of the main test results are shown below.

| Model | Accuracy |
|---|---:|
| Random Forest | 88.82% |
| Voting Classifier | 89.45% |
| XGBoost | 90.38% |
| Basic CNN | 91.64% |
| Advanced CNN | 91.33% |

The basic CNN achieved the highest accuracy among these models. XGBoost also performed well compared with the traditional machine learning models.

## Main Findings

- CNN models performed well on the image classification task.
- XGBoost gave the best result among the traditional machine learning models tested.
- Shirt images were difficult for several models to classify correctly.
- PCA helped improve the clustering results compared with using raw image pixels.
- K-Means on raw images did not produce good results.
- The Autoencoder approach did not perform better than PCA in these experiments.

## Tools and Libraries

- Python
- Jupyter Notebook
- Pandas and NumPy
- Matplotlib and Seaborn
- Scikit-learn
- TensorFlow / Keras
- XGBoost

## Repository Contents

- `AppliedAI_FashionMNIST.ipynb` – Main notebook containing the code, experiments and results.
- `README.md` – Project information and instructions.

## How to Run

1. Download the Fashion-MNIST CSV files from the Kaggle link above.
2. Open the notebook in Jupyter Notebook or Google Colab.
3. Update the dataset file paths to match where you saved the CSV files.
4. Install the required Python libraries if they are not already installed.
5. Run the notebook cells in order.

## Possible Next Steps

There are a few ways this project could be improved:

- Test the models on larger and more varied clothing datasets.
- Try other clustering methods, such as DBSCAN.
- Test more pre-trained models.
- Look at ways to improve the classification of similar clothing types.

---

**Author:** Abtin Ghorbani  
**Course:** MSc Artificial Intelligence  
**University:** Nottingham Trent University
