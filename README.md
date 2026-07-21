# Mars Terrain Segmentation

For this challenge we were given **2615** 64x128 grayscale images of Mars terrain, with pixels categorized in 5 classes, each representing a different type of terrain.
This is a semantic segmentation problem, where the goal is to assign the correct class label to each mask pixel.

The dataset consists of segmented images from Mars terrain. Each image is paired with a mask representing the class of each pixel:
- 0: Background
- 1: Soil
- 2: Bedrock
- 3: Sand
- 4: Big Rock
<img width="627" height="321" alt="image" src="https://github.com/user-attachments/assets/932cb97b-5c34-4ab7-a31d-094efea84e74" />


## Approach
We built several versions of a U-net model, experimented with a Dual U-net too, and tried to improve the performance with image pre-processing layers.

We had to deal with:
- the low quality of the images
- the low quality of the masks
- the class imbalance among the pixels

Our best result on the test set was obtained with a 4 blocks and 2 stacks U-Net model, with an IoU of 0.62.

A better explanation of the work we did can be found in the [report.pdf](report.pdf)

## Notebooks Organization
-The code for the data analysis can be found [here](DataAnalysis.ipynb)
-The code for the U-Net model can be found [here](Unet.ipynb)
-The code for the Dual U-Net model can be found [here](DualUnet.ipynb)

## Team Members

As part of the evaluation of the Artificial Neural Networks and Deep Learning course, we were asked to tackle two group challenges.

Here the proud members of the OverFritti team:
- Angelo Baturi
- Daniele Bergamaschi
- Lorenzo Bottelli
- Gianluca Carta
