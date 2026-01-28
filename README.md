🌾 Rice Leaf Disease Detection using Deep Learning (CNN)

This project focuses on building an image classification system to detect diseases in rice leaves using Convolutional Neural Networks (CNNs). The model analyzes leaf images and classifies them into healthy or diseased categories to support early detection in agriculture.

📌 Project Objective

To develop an automated deep learning model that can accurately identify rice leaf diseases from images, helping farmers and agricultural experts take timely action to improve crop health and yield.

🖼️ Dataset Description

The dataset consists of labeled images of rice leaves, including:

Healthy rice leaves

Leaves affected by different types of diseases

Images were preprocessed and resized before being used for training the deep learning model.

🛠️ Tech Stack

Programming Language: Python

Libraries & Frameworks:

TensorFlow / Keras (Deep Learning)

OpenCV (Image Processing)

NumPy, Pandas (Data Handling)

Matplotlib, Seaborn (Visualization)

🔍 Project Workflow

Data Preprocessing

Image resizing and normalization

Label encoding

Train-test split

Data Augmentation

Applied transformations such as rotation, flipping, and zooming

Increased dataset diversity and reduced overfitting

Model Building

Designed a Convolutional Neural Network (CNN) architecture

Added convolution, pooling, dropout, and dense layers

Model Training

Trained the CNN model on labeled rice leaf images

Monitored training and validation accuracy/loss

Model Evaluation

Evaluated performance using:

Accuracy

Confusion Matrix

Classification Report

🤖 Model Architecture

The CNN model includes:

Convolutional layers for feature extraction

Max-pooling layers for dimensionality reduction

Dropout layers to prevent overfitting

Fully connected (Dense) layers for classification

📈 Results

The CNN model successfully learned visual patterns of rice leaf diseases and achieved strong classification accuracy on unseen test images, demonstrating the effectiveness of deep learning in agricultural disease detection.

🚀 How to Run the Project

Clone the repository

git clone https://github.com/your-username/your-repo-name.git


Install required libraries

pip install -r requirements.txt


Open Jupyter Notebook

jupyter notebook


Run Rice leaf detection.ipynb step by step

🌟 Future Improvements

Expand dataset with more disease categories

Deploy as a mobile/web app for farmers

Use transfer learning models like ResNet or EfficientNet for higher accuracy

👨‍💻 Author

Bandike Mahesh (umamaheshbandike3@gmail.com)
Machine Learning & Deep Learning Enthusiast 🌱
