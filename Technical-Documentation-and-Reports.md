# Cloud image classification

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
NRBR or normalized red to blue ratio is a value between -1 and 1 which indicates how much red is in the pixel in relation to blue. This is useful to determine how transparent a cloud is and how much cloud cover there is. The average NRBR of all pixels in the image is used as a feature. [4]

NRBR = (red - blue) / (red + blue)

### GLCM
16 GLCM matrices are computed using the 4-bit (quantized) red channel of the image, each on a 100x100 pixel area of the image (no overlap). Each matrix is symmetrical, normalized, and direction invariant (step size 1). The features are computed for each GLCM and averaged. [2]

## Classification
The features are used to train a logistic regression algorithm using the gradient descent algorithm. This algorithm returns the softmax probability for each class which is shown to the user.

## Sources

[1] World Meteorological Organization. (2017). Classifying clouds. Retrieved from https://public.wmo.int/en/WorldMetDay2017/classifying-clouds

[2] Hall-Beyer, M. (2017, April 4). GLCM Texture: A Tutorial v. 3.0. Retrieved from https://doi.org/10.11575/PRISM/33280

[3] Brynolfsson, P., Nilsson, D., Torheim, T., Asklund, T., Karlsson, C., Trygg, J., Nyholm, T. & Garpenbring, A. (2017, June 22). Haralick texture features from apparent diffusion coefficient (ADC) MRI images depend on imaging and pre-processing parameters. Retrieved from https://doi.org/10.1038/s41598-017-04151-4

[4] Heinle, A., Macke, A. & Srivastav, A. (2010, May 6). Automatic cloud classification of whole sky images. Retrieved from https://doi.org/10.5194/amt-3-557-2010