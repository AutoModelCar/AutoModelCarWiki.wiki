# Overview

…

# Training the model

## Datasets

For training, several datasets can be used. We tried several established datasets and preprocessed them for our needs.
[GTSRB](http://benchmark.ini.rub.de/?section=gtsrb&subsection=news) (for classification) and [GTSDB](http://benchmark.ini.rub.de/?section=gtsdb&subsection=news) (for localization) are two famous datasets with German traffic signs that can be used if one needs a lot of training data.

To get a Machine Learning model that generalizes better to our specific use case, we also created and labelled several datasets on our own. These datasets contain images that were directly taken from the car and show our customly built traffic signs in the lab.

Generally, we got better results using our own datasets. However, this heavily depends on the Machine Learning algorithm that's being used. We ended up using SVMs with HOG features. This approach requires significantly less training data than neural networks do. For neural networks, it's better to either use GTSRB / GTSDB or generate even more training data than we did.

## SVM

…

# Using the model in ROS

## Finding candidates

…

## Evaluating candidates

…

# Ideas for future improvements

…

# Other approaches

## Neural networks

…