# Weather Image Classification using CNN

This project implements a Deep Learning model to classify images into four weather categories: **Cloudy, Rain, Shine, and Sunrise**. Built as part of my BSc in CSE, the model achieves a **82.14% validation accuracy**.

## Key Features
* **Custom CNN:** Multi-block architecture using Conv2D, MaxPooling, and Flatten layers.
* **Optimization:** Fine-tuned with the Adam optimizer (Learning Rate: 0.0001).
* **Regularization:** Uses Batch Normalization and high Dropout (0.6) to ensure stability.
* **Analysis:** Includes a Confusion Matrix and Accuracy/Loss curves for performance tracking.

## Performance
The model demonstrates strong convergence with a consistent downward trend in validation loss. 
* **Training Accuracy:** ~93%
* **Validation Accuracy:** 82.14%

## 🛠️ Tech Stack
* **Framework:** TensorFlow / Keras
* **Math/Logic:** NumPy, Scikit-learn
* **Visualization:** Matplotlib, Seaborn

## How to Use
1. Clone the repo: `git clone https://github.com/FairoozProva/[Your-Repo-Name].git`
2. Install dependencies: `pip install tensorflow seaborn scikit-learn matplotlib`
3. Load the model: 
   ```python
   from tensorflow.keras.models import load_model
   model = load_model('Weather_Final_Model_78.h5')
