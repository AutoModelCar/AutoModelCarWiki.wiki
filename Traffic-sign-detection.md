# Overview

We use a Machine Learning approach to detect traffic signs. This means that the project is split into two big parts: Training the ML model, and then using it in the ROS module.

We tried several different Machine Learning algorithms. Initially, we started out with neural networks, which didn't work sufficiently for a number of reasons. Still, we describe that approach at the end of this document, because we think that it might be promising to continue working on this in the future.

In the end, we decided to use SVMs with HOG features. In the following, we will describe how to train the model, and how it works in ROS.

In professional literature, detecting traffic signs is usually done in these two steps:

* Localization: Finding (possible) the location of possible signs in a large image
* Classification: Given a cropped image where only a sign (or maybe nothing relevant) is visible, classify whether it's a sign or not, and which sign it is

We roughly follow these steps, but the first step is just a very rough localization that we call finding candidates.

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

We recorded videos of these two SVMs in action:

* [own27](https://drive.google.com/open?id=0B_Kof8cSs3Y7NGxBdDR4dzBseG8): SVM trained with 27 images
* [own20](https://drive.google.com/open?id=0B_Kof8cSs3Y7N2R4MS0xOUZqUTQ): SVM trained with 20 images

When viewing both of the videos next to each other, it becomes clear that `own27` is doing a much better job. We're also using these names (`own27.svm` / `own20.svm`) as file names for the SVMs. A closer analysis of the results is given later in the section *Evaluating the results*.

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

## Using an acceptable amount of CPU resources

An important consideration of the project is that we shouldn't completely block the CPU, but should also let other packages work. To be able to do this, we make sure that our launched node is [nice](https://en.wikipedia.org/wiki/Nice_(Unix)).

We configured our launch file to automatically enable niceness for our node. This means that if other important nodes want to do work on the CPU, we are nice and let them have the resources. But if not many other nodes are running on the car, then we take the CPU resources, because they are available and it wouldn't make sense to just leave them without work.

## Launch file

We created a special launch file that takes care of starting the node with the `nice` property.

# Evaluating the results

## SVM

The accuracy of the SVM that we ended up using can be seen in this video: 

https://drive.google.com/open?id=0B_Kof8cSs3Y7NGxBdDR4dzBseG8

It's able to find most of the traffic signs and finally we managed to improve performance enough to run this exact SVM on the car.

This video should showcase that the SVM works extremely well in most cases. Therefore we will also focus on the not so good cases for the remainder of this section.

### Flickering

Very small changes to the image can sometimes lead to a different prediction, as shown in this example:

![](https://i.imgur.com/DiDhIAL.png)
![](https://i.imgur.com/2jfFzzh.png)

Of course to the human eye, this difference in prediction looks very weird. It still shouldn't be a huge problem for using the module, because one can just reuse the same prediction for several frames.

### Very small signs

Dealing with very small signs is hard because small subimages don't work for the SVM HOG approach. In this image, we only find one sign. This is because it's slightly closer to the camera than the other sign.

![](https://i.imgur.com/7eqnhA3.png)

One frame later, we can detect both signs because they're now close enough to the camera:

![](https://i.imgur.com/HBLUISN.png)

We spent some time measuring the distances, and usually the maximum distance at which we're able to detect cars is a bit larger than 1 meter. After that, the signs just become too small. Again, this shouldn't be a huge problem for using the module, because the signs are always recognized as soon as they get close enough.

Additionally, the >1 meter distance seems to be quite sufficient to find small signs:

![](https://i.imgur.com/Wiw0rfX.png)

In theory, there is also a maximum image size. Because the SVM HOG approach uses sliding windows, we need to configure some sensible maximum image size. In practice, we found that this rarely messes up detection.

### Finding multiple signs

To give an example where our model works well, it's generally not a problem to detect multiple signs, e.g. for this image:

![](https://i.imgur.com/r3DpVIP.png)

The number of signs that we can detect is only limited by how much time we want to spent on detection. If we don't want to exceed 1 second then it's not possible to detect a large number of signs (like above 5). In the lab we don't have that many signs, so we don't really hit that limit here. If the signs are very close to the camera (i.e. more expensive to analyse) then finding two signs can also be expensive, but this heavily depends on the exact image being used.

### Weird angle

Our model also works well in the case of bad angles. This is because we spent extra time on making this work by adapting training for this case.

![](https://i.imgur.com/lif3M5v.png)
![](https://i.imgur.com/HrDIdB7.png)


## Candidate finding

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