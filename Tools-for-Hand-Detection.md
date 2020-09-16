# 1. Background Substraction
 - [Article](https://towardsdatascience.com/training-a-neural-network-to-detect-gestures-with-opencv-in-python-e09b0a12bdf1)
 - [GitHub](https://github.com/athena15/project_kojak)

# 2. Hand Keypoint Detection (OpenPose: 21 keypoint model for hands)

 - [Article](https://www.learnopencv.com/hand-keypoint-detection-using-deep-learning-and-opencv/)
 - [GitHub](https://github.com/spmallick/learnopencv/tree/master/HandPose)

![](https://www.learnopencv.com/wp-content/uploads/2018/10/hand-output-keypoints.jpg)

# 3. Object Tracking with Changing color-space (OpenCV)
 - [Article](https://dev.to/amarlearning/finger-detection-and-tracking-using-opencv-and-python-586m)
 - [Article including fingers extraction](https://www.researchgate.net/profile/Yousra_Ben_Jemaa/publication/225149336_Hand_Localization_and_Fingers_Features_Extraction_Application_to_Digit_Recognition_in_Sign_Language/links/0c96053217fcab0242000000/Hand-Localization-and-Fingers-Features-Extraction-Application-to-Digit-Recognition-in-Sign-Language.pdf)
 - dont work with changing light conditions and skin colors
 - Histogram tends are more accurate and takes into account current light conditions

# 4. Hand recognition example with OpenPose([Article](https://medium.com/@apofeniaco/into-the-problem-of-hand-recognition-da30797450fe))
 1. Image classification: 
    - using a classifier: receive as input an image, will return probability
    - using a classifier for neuronal Networks, which was trained on an dataset containing images labeled as hands
 2. Hand detection: 
    - Object detection: different objects and their locations as output
    - using detection network (R-CNN, Fast R-CNN, Faster R-CNN, YOLO or SSD)
    - using detection network with same base network (Fast R-CNN + ResNet, SSD + MobileNet, SSD + ResNet, etc.)
    - requirement: pre-trained model and hands dataset (1000 Images, ground truth labels)
    - last layer of the model are re-trained with custom data

![Hand recognition](https://github.com/victordibia/handtracking/blob/master/images/chess1.gif)

 3. Gesture detection:
    - End-to-end-training on neuronal network with dataset of hand gestures
 4. [Keypoint detection](https://github.com/gitkatrin/gesture_project/wiki/Ideas-for-Hand-gesture-recognition#2-hand-keypoint-detection-openpose-21-keypoint-model-for-hands):
    - Posedetector (OpenPose [attention: using this with hand detector turned on, the more people on the scene the slower it will run])
    - Openpose: 125 keypoints between bodies, faces, foot and hands (hand: 21 Keypoints; 4 each finger, 1 wrist)
    - Victor Dibia hand detector, then run OpenPose keypoint detection
 5. 3D keypoint detection ([Article](https://sites.google.com/site/geliuhaontu/home/cvpr2019)):
    - trained neuronal network to lern the relationship between 3d-pose and 2d-pose

![](https://15e1d750-a-62cb3a1a-s-sites.googlegroups.com/site/geliuhaontu/home/cvpr2019/cvpr2019_teaser.png?attachauth=ANoY7coK-4xk9JFm4yg_XOgV7mvXc2vEuBda0xougG0sBu9V6QWWg4SwVh0qyMC9PP0dbJV-dKkAuhF3bcCC6q76hH2b6DbOfniEatDoM5L4JO5BPeqjnNMISc524moeeGLGSN0087pAtZltWQmJtDWk6mxZIDf7bNFXdyLQTOfVmu-R3HOmoodDsMUtL2tcTMUAPVGVI-MNFsS0iLGTSfEVos91demuwNyTgG3l1ymV-AJewhCeqNI%3D&attredirects=0)

# 5. Hand recognition example without OpenPose ([Article](https://medium.com/@apofeniaco/training-a-hand-detector-like-the-openpose-one-in-tensorflow-45c5177d6679))
 - output: 21 maps, one for each keypoint; each point of the map giving the probability for that keypoint 
 - joining the points with the highest value for each map
 - Neuronal network: CPM (Convolutional Pose Machines):
    - Sequence of stages: 
        - each stage produces a belief map for the position of each part
        - each stage takes as input both the image features and the belief map produced by the previous stage
    - number of stages ≠ number of keypoints
    - Adding more or less stages affects the accuracy and the execution time
 - VGG-19 Model
 - Train network with hands dataset and label data (define loss function)
 - disired belief maps: putting Gaussian peaks at ground truth locarions of each body part
 - Train the network:
    - dataset from CMU: Hands from Synthetic Data (containing different perspectives of a 3D hand model on a lot possible poses)
    - **Reality-Gap-Problem** (getting good results on Synthetic Data but not that good when we evaluate real data)
 - better results with:
    - training with bigfer dataset
    - resizing the belief maps to the original image size
    - giving the most likely position of each keypoint