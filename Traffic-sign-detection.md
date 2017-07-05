# Overview

We use a Machine Learning approach to detect traffic signs. This means that the project is split into two big parts: Training the ML model, and then using it in the ROS module.

We tried several different Machine Learning algorithms. Initially, we started out with neural networks, which didn't work sufficiently for a number of reasons. Still, we describe that approach at the end of this document, because we think that it might be promising to continue working on this in the future.

In the end, we decided to use SVMs with HOG features. In the following, we will describe how to train the model, and how it works in ROS.

## Project goal

We want to take the camera image from ROS and then find traffic signs. It's also important that we're able to show where in the image the traffic sign was found. For visualization purposes, we draw a bounding box for this.

![](https://i.imgur.com/xzEgF4z.png)

For now, we only want to find this red triangle sign. There are two additional important constraints:

* False positives should be avoided (i.e. we want a very high precision, while not hurting recall too much)
* The total running time per analysed frame has to be smaller than 1 second, when running on the car

# Training the model

## Datasets

For training, several datasets can be used. We tried several established datasets and preprocessed them for our needs.
[GTSRB](http://benchmark.ini.rub.de/?section=gtsrb&subsection=news) (for classification) and [GTSDB](http://benchmark.ini.rub.de/?section=gtsdb&subsection=news) (for localization) are two famous datasets with German traffic signs that can be used if one needs a lot of training data. These datasets contain traffic sign images that were taken from cars on real streets.

To get a Machine Learning model that generalizes better to our specific use case, we also created and labelled several datasets on our own. These datasets contain images that were directly taken from the car and show our customly built traffic signs in the lab.

Generally, we got better results using our own datasets. However, this heavily depends on the Machine Learning algorithm that's being used. We ended up using SVMs with HOG features. This approach requires significantly less training data than neural networks do. For neural networks, it's better to either use GTSRB / GTSDB or to generate even more training data than we did.

When more training data is necessary, one can manipulate the individual images slightly, e.g. do a small skew or blur. This way, much more training data can be created on the fly.

## SVM

Our final Machine Learning model uses SVMs with HOG feature. This has one huge advantage: Very little training data is needed. We can create a good model using ~20 training images and a really great one with ~30. Of course, this only works when some constraints for the images are met:

* They need to have a good quality
* They need to be sufficiently distinct from each other, i.e. having two images that look nearly the same won't help much
* They need to show all/most of the cases how the sign might look when predicting. This means it's important to show signs in different sizes, distances, angles and lightning conditions

# Using the model in ROS

## Creating workspace and pacakge
Our program needs cv_bridge package and image_transport package. The cv_bridge package is used for converting image between ROS image messages and OpenCV images. The image_transport package is used for subscribing and publishing images.
## The workflow among nodes
The workflow of the entire workspace is:
## The structure of code
### Receiving images
### Finding candidates
### Loading SVM file and starting detection
### Publishing result
…



…

# Ideas for future improvements

…

# Other approaches

## Neural networks

…