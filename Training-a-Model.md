Model training for this project is initiated with the `neuston_net.py TRAIN` command. 

A number of decisions are involved in the setup and training of a new image-classification NN model.
* base neural-net architecture
* training dataset
* training limits
* data augmentation options
* training results/statistics

This page gives an overview of the options available to the user. Additional details like examples, and use-cases, commands and tools can be found on their respective wiki pages.

## Model Architecture
Pytorch, the underlying NN library this project uses, comes bundled with a number of known CNN architectures for classification, listed below. These CNNs can be initialized with random weights or pre-trained weights (trained on the imagenet dataset). See [Model Adjustments](link) for details.

* inception_v3
* alexnet
* squeezenet
* vgg: vgg11 vgg13 vgg16 vgg19
* resnet: resnet18 resnet34 resnet50 resnet101 resnet152
* densenet: densenet121 densenet161 densenet169 densenet201 
* inception_v4 *recently added as a custom model (not built in to pytorch, no pre-trained weights option)

## Training Datasets
This is the body of labeled data/images used during training and validation. See [Dataset Adjustments](link) for details

## Training Limits

## Data augmentation

## Output Statistics