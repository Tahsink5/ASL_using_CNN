                 American Sign Language (ASL) Alphabet Recognition Using CNN

<img width="775" height="702" alt="Screenshot 2026-12-12 205554" src="https://github.com/user-attachments/assets/9e31a6c6-e568-4dcb-9147-1ebe0070bda1" />                 
                 
Overview:
This project implements an American Sign Language (ASL) Alphabet Recognition System using Convolutional Neural Networks (CNNs). The model classifies hand gesture images into 29 classes, including A-Z, DEL, SPACE, and NOTHING. It also supports real-time recognition using a webcam and OpenCV.

Technologies Used:

•	Python

•	TensorFlow

•	Keras

•	OpenCV

•	NumPy

•	Matplotlib

•	Scikit-Learn

•	Jupyter Notebook

Dataset:
Dataset: ASL Alphabet Dataset (Kaggle)
https://www.kaggle.com/datasets/grassknoted/asl-alphabet

Dataset Statistics:

Parameter	Value

Classes	29

Images per Class	200

Total Images	5,800

Training Images	4,640

Validation Images	1,160

Classes include A-Z along with del, space, and nothing.

Data Preprocessing:
•	Image resizing (128 × 128)
•	Pixel normalization
•	Data augmentation
•	Dataset batching
•	Train-validation split

Augmentation Techniques:
RandomFlip("horizontal")
RandomRotation(0.1)
RandomZoom(0.1)
RandomContrast(0.1)

Model Architecture:

The CNN model consists of:

•	Conv2D

•	BatchNormalization

•	MaxPooling2D

•	GlobalAveragePooling2D

•	Dense Layers

•	Dropout

•	Softmax Output Layer

Model Parameters:
Parameter	Count
Total Parameters	492,765
Trainable Parameters	491,805
Non-Trainable Parameters	960
Training Configuration
Parameter	Value
Image Size	128 × 128
Batch Size	32
Epochs	15
Optimizer	Adam
Loss Function	Sparse Categorical Crossentropy

Results:
Metric	Value
Training Accuracy	78.21%
Validation Accuracy	88.53%
Training Loss	~0.60
Validation Loss	~0.40

Sample Predictions:
Image	Predicted Class	Confidence
A.jpg	A	69.13%
B.jpg	B	95.87%
C.jpg	C	100.00%
D.jpg	D	99.93%
P.jpg	P	100.00%
Z.jpg	Z	73.76%

Real-Time Webcam Recognition:

The trained model is integrated with OpenCV for live ASL gesture recognition.

Features:

•	Live webcam input

•	Region of Interest (ROI) detection

•	Real-time prediction

•	Confidence score display

•	Automatic image capture

Project Structure:
ASL_Alphabet_CNN_Project/
│
├── ASL_Alphabet_CNN_Project.ipynb
├── config.py
├── data_pipeline.py
├── model_builder.py
├── train.py
├── predict.py
├── screenshot_predict.py
├── webcam_predict.py
│
├── saved_model/
│ ├── asl_model.keras
│ └── class_names.json
│
├── accuracy_graph.png
├── loss_graph.png
└── captured_images/

Usage:
Train the Model
python train.py
Predict from Image
python predict.py
Screenshot Prediction
python screenshot_predict.py

Webcam Prediction:
python webcam_predict.py

Advantages

•	High validation accuracy
•	Lightweight CNN architecture
•	Fast inference
•	Easy deployment
•	Supports image and webcam-based predictions

Limitations:
•	Supports only static ASL gestures
•	Performance depends on image quality and lighting
•	Limited to ASL alphabet recognition

Future Improvements:
•	Transfer Learning (MobileNetV2, ResNet)
•	Mobile application deployment
•	Dynamic gesture recognition
•	ASL-to-text conversion
•	Voice-enabled translation
•	Sentence generation from recognized signs

Conclusion:
The project successfully demonstrates ASL alphabet recognition using CNNs, achieving 88.53% validation accuracy on a balanced dataset of 5,800 images. The system performs well on unseen images and supports real-time webcam-based gesture recognition, making it a strong foundation for assistive communication applications.


