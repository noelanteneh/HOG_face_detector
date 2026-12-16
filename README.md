# HOG Feature Extraction

A small computer vision project demonstrating Histogram of Oriented
Gradients (HOG), a feature extraction technique commonly used in image
processing and object detection.

The project uses an example image from `scikit-image` to convert an RGB
image to grayscale, extract HOG features, and visualize the gradient
information.

## What It Does

-   Loads an example image using `scikit-image`.
-   Converts the image from RGB to grayscale.
-   Extracts Histogram of Oriented Gradients (HOG) features.
-   Displays the original grayscale image alongside its HOG
    visualization.

## Technologies Used

-   Python
-   scikit-image
-   Matplotlib

## Installation

Install the required libraries:

``` bash
pip install scikit-image matplotlib
```

## Run the Project

Open the notebook in Jupyter and run the cells.

The main steps are:

1.  Load an example image.
2.  Convert the image to grayscale.
3.  Extract HOG features and generate the visualization.
4.  Display the original image and HOG visualization side by side.

## About HOG

Histogram of Oriented Gradients is a feature descriptor that represents
an image using the distribution of edge directions and gradient
magnitudes. It can be used by machine learning models for tasks such as
object and face detection.

**Note:** This project demonstrates HOG feature extraction and
visualization. HOG alone does not detect or recognize faces. A trained
classifier, such as an SVM, is needed to build a complete HOG-based face
detection system.

## Author

Noel Anteneh

GitHub: https://github.com/noelanteneh
