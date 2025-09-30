Dataset : https://www.kaggle.com/datasets/matheuseduardo/flickr-faces-dataset-resized

Human Face Generation using DCGAN

This project implements a Deep Convolutional Generative Adversarial Network (DCGAN) to generate realistic human faces. The model is trained on the Flickr-Faces-HQ dataset (FFHQ) (resized to 64×64).

GANs consist of two neural networks:

Generator: learns to create realistic images.

Discriminator: learns to distinguish between real and fake images.

During training, both networks compete until the generator produces images that are indistinguishable from real ones.

⚙️ Steps in the Notebook
Step 1: Loading & Preprocessing the Data

Load images from dataset directory

Convert to RGB and resize to 64×64

Normalize pixel values to [-1, 1]

Convert to TensorFlow dataset with shuffling and batching

Step 2: Visualizing the Dataset

Display sample images from the dataset

Step 3: Building the Models

Generator: Uses transposed convolutions (upsampling) to generate images from random noise

Discriminator: A CNN classifier to distinguish real vs fake images

Step 4: Define Loss & Optimizers

Loss Function: Binary Crossentropy

Optimizers: Adam optimizer for both generator and discriminator

Step 5: Training

Alternating updates between generator and discriminator

Periodically save and display generated images
