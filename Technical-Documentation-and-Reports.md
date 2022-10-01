# Cloud image classification

## Background
(Cite sources and describe how clouds can be distinguished from each other)

## Preprocessing
Prior to classification, the image is resized to be 400x400 pixels.

## Features
All features are normalized to be approximately between 0 and 1.

- Average NRBR
- GLCM energy
- GLCM contrast
- GLCM mean
- GLCM standard deviation
- Bias (1)

### Average NRBR
NRBR or normalized red to blue ratio is a value between -1 and 1 which indicates how much red is in the pixel in relation to blue. This is useful to determine how transparent a cloud is and how much cloud cover there is. The average NRBR of all pixels in the image is used as a feature.

NRBR = (red - blue) / (red + blue)

### GLCM
16 GLCM matrices are computed using the 4-bit (quantized) red channel of the image, each on a 100x100 pixel area of the image (no overlap). Each matrix is symmetrical, normalized, and direction invariant (step size 1). The features are computed for each GLCM and averaged.

## Classification
The features are used to train a logistic regression algorithm using the gradient descent algorithm. This algorithm returns the softmax probability for each class which is shown to the user.