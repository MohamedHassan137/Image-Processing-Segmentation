#  Image Processing & Segmentation Project

# Overview

This project demonstrates fundamental techniques in **image processing** and **computer vision**, including:

* Image segmentation using clustering algorithms
* Edge detection using classical operators
* Visualization of results for comparison

The goal is to explore how different algorithms interpret and process images at the pixel level.

---

# Features

# 1. Image Loading

* Loads multiple images from a folder
* Converts images from BGR to RGB format for correct visualization

---

# 2. Image Segmentation

# K-Means Segmentation

* Clusters pixels into **K groups**
* Reconstructs the image using cluster centers
* Helps in reducing color complexity

# Agglomerative Clustering

* Hierarchical clustering approach
* Groups pixels based on similarity
* Includes image resizing for performance optimization

---

# Image Preprocessing

# Grayscale Conversion

* Converts RGB image into grayscale
* Required for edge detection algorithms

---

# Edge Detection Techniques

# Sobel Operator

* Detects edges using gradients in X and Y directions
* Produces magnitude of edges

# Prewitt Operator

* Similar to Sobel but uses different kernels
* Simpler approximation of gradients

# Canny Edge Detector

* More advanced edge detection
* Includes noise reduction + edge tracking

---

# Technologies Used

* Python
* OpenCV (`cv2`)
* NumPy
* Matplotlib
* Scikit-learn

---

# Example Outputs

The project visualizes:

* Original Image
* Segmented Image (K-Means / Agglomerative)
* Edge Detection Results:

  * Sobel
  * Prewitt
  * Canny

---

# Learning Outcomes

From this project, you will understand:
* How clustering works on image pixels
* How filters and kernels extract features
* Why Canny is more robust than Sobel and Prewitt

---

# Future Improvements

* Add SVM or ML-based segmentation
* Integrate deep learning (CNN-based segmentation)
* Add performance comparison metrics
* Build a simple GUI for interaction
  
# Author

Mohamed Khallaf
Computer Science Student | Data Science and AI
