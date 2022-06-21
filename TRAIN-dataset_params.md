## Datasets
Specifying a dataset is done via the **SRC** positional argument
> `neuston_net.py TRAIN SRC MODEL TRAINING_ID`

`SRC` may be a Dataset Directory, or a Dataset CSV.
* Dataset Directory - a directory who's sub-directories are the dataset's class labels. Images in these sub-directories are used for training and validation.
* Dataset CSV - a csv file that specifies multiple Dataset Directories, and how classes from each ought be combined. For more details, including how to create a dataset CSV, see [neuston_util.py MAKE_DATASET_CONFIG]()


## Dataset Parameters
The following are flags used to adjust a dataset during training.

```
Dataset Adjustments:
  --seed SEED             Set a specific seed for deterministic output & dataset-splitting reproducability.
  --split T:V             Ratio of images per-class to split randomly into Training and Validation datasets.
                          Randomness affected by SEED. Default is "80:20"
  --class-config CSV COL  Skip and combine classes as defined by column COL of a CSV configuration file.
  --class-min MIN         Exclude classes with fewer than MIN instances. Default is 2.
  --class-max MAX         Limit classes to a MAX number of instances. 
                          If multiple datasets are specified with a dataset-configuration csv, 
                          classes from lower-priority datasets are truncated first.
```

### Images for Training and Validation (`--split`)
The IFCB Classifier uses Supervised Learning to train its image classification neural net models. This technique necessitates a body of labeled data to train the neural net as to what "class" or grouping an image should be identified as belonging to. If allowed to run indefinitely a neural net will learn how to correctly identify images in the training dataset but fail when presented novel data, ie fail to generalize its classification task. To prevent this from happening, a validation dataset is commonly used. The validation dataset is not used to train the model's weights and biases, and is instead used to evaluate the performance of the in-training neural net on data the neural net hasn't directly trained on or learned. During training, when performance of a model against the validation dataset stops improving and starts to worsen, we know that the model has passed a threshold whereby it is no longer generalizing (a good place to stop training).

Neuston Net automatically selects a proportion of images from the SRC dataset to separated out into a Training dataset and a Validation dataset. It does so on a per-class basis such that the proportion of training and validation images stays consistent within a given class (particularly important when the number of instances/images between classed can vary widely). The images are selected at random (but see below) and the ratio of images between Training and Validation datasets can be set using `--split`. By default, the SRC dataset is split "80:20", where 80% of images are used for Training, and the remaining 20% are used for Validation.


### Randomization (`--seed`)



### Class Configuring

