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

For an implementation of SVMs, we make use of [dlib](http://dlib.net), which works in Python, as well as in C++. There's also some helpers for using dlib in ROS.

To make things easier, we decided to do the prototyping and training in Python. The ROS part is of course done completely in C++. For examples on how to train the SVM, one can look at our Jupyter notebooks.

## Resulting models

Deciding on which SVM to select, is a matter of finding a good trade-off between accuracy and performance. Using the 27 images of our favored dataset `training` yields an extremely accurate model, but also quite a slow one.

The alternative is only using the first 20 images. This still gives a good model. The difference is that this one has less accuracy, but much better performance.

Of course, which model to take is a question of what performance one wants to have and how exactly the model is being used. In the ROS package, we use the more accurate model, but do a lot of preprocessing to make sure that we query the model as few times as possible.

# Using the model in ROS

## Required packages

Our program needs the `cv_bridge` and `image_transport` packages. The `cv_bridge` package is used for converting image between ROS image messages and OpenCV images. The `image_transport` package is used for subscribing and publishing images.

## Structure of the workspace

There is only one package named `traffic_sign_detection` in the workspace (e.g. `traffic_sign_ws` for debugging or `catkin_ws_user` for general use). And inside the package there is only one node also named `detection` doing the image receiving, preprocessing, detecting and publishing.

## Structure of the code

### Receiving images

The node detection subscribes topic app/camera/rgb/image_raw. So it will receive image frames taken from the camera. By using package cv_bridge, it will convert the image to OpenCV.

### Finding candidates

…

### Loading SVM file and starting detection

…

### Publishing result
…

# Evaluating the results

…

# Ideas for future improvements

In terms of accuracy the SVM model is already working very well. The main pain point is the speed. To improve this one could:

* Make candidate finding smarter, e.g. using Bayesian filters or just by adding more heuristics for good candidates
* Try different libraries for SVMs
* Completely get rid of SVMs and use a faster algorithm
* Try to make the neural network approach work

# Other approaches

## Neural networks

We spent a lot of time trying to make deep learning work for this use case. There were some good results, but in the end we decided to drop this approach in favor of SVMs with HOG features.

Neural networks are very good for traffic sign classification (i.e. after already having localized a possible sign). Using a datset like GTSRB, we managed to get above human performance. However, localizing the sign in the image is much more difficult. With a dataset like GTSDB, we can get about 97% accuracy for real world images, but it generalizes much much worse to our lab images. Because we didn't have much data for lab images, we weren't able to train for our specific use case.

Instead of trying to localize signs, we tried a sliding window approach with candidate finding, very similiar to what we did for SVMs. This didn't work well enough for neural networks because the SVM got better result (since it needed much less training data). But it was still worth experimenting with this, because we ended up using many of those ideas for the SVM approach.

Another big problem was that we had a hard time running deep learning libraries on the car. We spent a lot of time trying to make tensorflow or caffe run on the car, but for our case it never worked because of ProtoBuf compile errors.