# data-science-projects
# Naincy_datasciencesummerinternship
## Fashion-MNIST Clothing Classification using Deep Learning

### Project Overview
This project uses **Deep Learning (Artificial Neural Network)** with **TensorFlow/Keras** to classify clothing images from the Fashion-MNIST dataset. The model is trained to recognize different categories of clothes such as T-shirt, Trouser, Dress, Bag, Sneaker, etc.

### Technologies Used
* Python
* TensorFlow / Keras
* NumPy
* Pandas
* Matplotlib
* Scikit-learn
* Seaborn

### Dataset
Fashion-MNIST dataset contains grayscale images of clothing items.
* **Training Images:** 60,000
* **Testing Images:** 10,000
* **Image Size:** 28 × 28 pixels
* **Total Classes:** 10

#### Classes:
* T-shirt/top
* Trouser
* Pullover
* Dress
* Coat
* Sandal
* Shirt
* Sneaker
* Bag
* Ankle boot

  ## Project Workflow

### 1. Load Dataset
* Loaded Fashion-MNIST dataset using TensorFlow.

### 2. Data Preprocessing
* Normalized pixel values (0–255 → 0–1)
* Prepared training and testing datasets

### 3. Data Visualization
* Displayed sample clothing images using Matplotlib.

### 4. Build Neural Network
**Architecture:**
* Flatten Layer
* Dense (300 neurons, ReLU)
* Dense (100 neurons, ReLU)
* Dense (50 neurons, ReLU)
* Output Layer (Softmax)

### 5. Train Model
* **Optimizer:** Adam
* **Loss Function:** Sparse Categorical Crossentropy
* **Epochs:** 10
* **Validation Split:** 20%

### 6. Apply Dropout
* Used Dropout layers to reduce overfitting and improve generalization.

### 7. Model Evaluation
**Generated:**
* Accuracy Graph
* Validation Graph
* Confusion Matrix
* Predictions on test images

---

## Results
The model successfully predicts clothing categories from images and compares predictions with actual labels.

---

## Future Improvements
* Increase epochs
* Hyperparameter tuning
* Add CNN model for higher accuracy
* Improve visualization

---

## Author
**Roushni raj**  
Computer Science Student
