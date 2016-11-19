#Till Krüger’s algorithm

A line detection algorithm we tested was created by [Till-Julius Krüger](http://www.mi.fu-berlin.de/inf/groups/ag-ki/Theses/Completed-theses/Bachelor-theses/2015/Krueger/index.html
) as his bachelor thesis.

# Inverse Perspective Mapping

In order to correctly detect traffic lanes and situation on the road in general, the optimal input would be vertical bird's eye image of current situation. Because our camera is mounted almost horizontally on top of our car, the input image has completely different perspective. Using homography projection we can transform the perspective of horizontal image into equivalent of vertical view, especially to make distorted borders of traffic lanes look parallel. This particular homography projection is called Inverse Perspective Mapping (IPMapping) and it's done by multiplication of input image with projection matrix. This matrix is calculated using the parameters of used camera and differs for each model. Input parameters are camera's horizontal and vertical focal length, horizontal and vertical optical center of the camera, the height of camera from the ground and angle of how much the camera is tilted toward the ground against horizontal position. The focal lengths and optical centers of our camera can be measured by ROS camera_calibration package, the height and angle by suitable tools. Once we have those values, we can build the inverse transformation matrix:

Where  and  are focal lengths,  and  are optical centres,  and  where  is the angle of the camera.
Using this matrix, we could directly transform the image, but because of complexity of this task, we precalculate a matrix of same size as the input, each point containing the location of where corresponding pixel of input image should be mapped to in output image. Then, with every camera frame we just go through input image, look at precalculated matrix and build new remapped picture. In this implementation, described IPMapping is done by separate ROS node that subscribes to camera and publishes remapped pictures in greyscale.

# Edge detection

We include IPMapper in our node instead of having it as separate node and we also transformed only the bottom half of input image that contains the road. Before we begin scanning the image for edges, we (only once per execution) generate scanlines, i.e. line segments in which we will later look for the edges. Scanlines are horizontal, perpendicular to straight lines in road image, generated inside predefined region of interest with predefined vertical distance. After receiving and transforming image from camera we walk along each of these scanlines and look for edges (significant transition from light to dark or dark to light grey). This is detected using kernel of size 5, where we subtract values in the left side of kernel and add those on right side of kernel (along with the same from previous and next row of image) to final sum, which corresponds to the gradient of this part of image. If the absolute value of this sum is higher than predefined threshold, we found an edge in the image at this position. Detected edges also have minimum distance in a scanline between them so we always detect only the most significant part of one edge.

# Lane Markings

Detected edges are further filtered and paired so that each edge with positive gradient value has its other edge with negative gradient. These pairs of edges represent the beginning and the end of white line on black road. Resulting lane marking is in the center of these points. Detected lane markings are then sorted into three groups, each of these groups representing region where left, central and right line of traffic lane is expected to be. Note that with our camera Intel RealSense SR300 we almost never get any results in left region because of the camera’s viewing angle. The primary sorting criteria is proximity of lane marking to previously detected polynomials (one in each of these three positions), secondary criteria (or if no polynomials were detected) is proximity to predefined default vertical lines.
RANSAC
Having these three groups of lane markings, next step is to find three polynomials which represent (are supported by) most of these lane markings. In each group, we sort lane markings vertically and divide them into three equal-sized groups – the top, central and bottom one. Then we select one from each of these groups and create Newton’s polynomial supported by these three lane markings. We check if the polynomial is valid, i.e. it’s not far from previous polynomial or from default line and we count supporter proportion (how many of lane marking lie close enough to the polynomial). If polynomial is valid and has high enough supporter proportion, we use it, otherwise we repeat this lane-creation process until we find one good enough or until we reach iteration count limit.

# Lane polynomial

Last step is to use detected polynomials for creating the result lane polynomial which should represent center of the road that we are supposed to follow. If we detected only one polynomial, we use this one. If we detected more than one, we compare their gradient and supporter proportion and use the best one. Because these polynomials are shifted from the beginning, we can’t use them directly. Instead we get values at three positions inside of image and create new Newton polynomial using these three points, shifted towards zero by the value of corresponding default line position. This way we obtain polynomial centered around zero, which can be used for setting the steering angle of our car by computing derivative at certain point or getting the angle inside of right triangle using the arctangent of polynomial value and distance from beginning.

Vaclav' Blahut

Faculty of Informatics

Masaryk University Brno

395963@mail.muni.cz