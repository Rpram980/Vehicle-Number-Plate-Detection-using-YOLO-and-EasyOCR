# Vehicle Registration Plate Recognition

![Project Banner](vrpr.png)


📘 Introduction

Vehicle Number Plate Detection is a Computer Vision-based system that detects and recognizes vehicle registration numbers using YOLOv8 and EasyOCR.
It also integrates the RTO API to automatically fetch the vehicle owner's details based on the recognized number plate.

This project was developed by Ram Prakash Sharma
 as part of an advanced Machine Learning and AI implementation using Python.

🧠 Features

Real-time vehicle detection using YOLOv8

Text extraction from number plates using EasyOCR

Automatic vehicle owner detail retrieval via RTO API

Works with both images and live video streams

Modular and easy-to-extend architecture

⚙️ Installation

Follow these steps to set up and run the project locally:

Clone the repository:

git clone https://github.com/Rpram980/Vehicle-Number-Plate-Detection.git


Navigate to the project directory:

cd Vehicle-Number-Plate-Detection


Install dependencies:

pip install -r requirements.txt

🚀 Usage

Import dataset:

py DataSet/importDataSet.py


Train the YOLOv8 model:

py Train/train.py


Run real-time detection:

py Src/main.py

🧰 Tools & Technologies

Python

OpenCV

YOLOv8

EasyOCR

   ```


