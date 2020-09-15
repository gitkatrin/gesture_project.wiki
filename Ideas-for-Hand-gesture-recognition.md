**1. Background Substraction**
 - [Article](https://towardsdatascience.com/training-a-neural-network-to-detect-gestures-with-opencv-in-python-e09b0a12bdf1)
 - [GitHub](https://github.com/athena15/project_kojak)

**2. Hand Keypoint Detection** (OpenPose: 21 keypoint model for hands)

 - [Article](https://www.learnopencv.com/hand-keypoint-detection-using-deep-learning-and-opencv/)
 - [GitHub](https://github.com/spmallick/learnopencv/tree/master/HandPose)

![](https://www.learnopencv.com/wp-content/uploads/2018/10/hand-output-keypoints.jpg)



**3. Object Tracking with Changing color-space (OpenCV)**
 - [Article](https://dev.to/amarlearning/finger-detection-and-tracking-using-opencv-and-python-586m)
 - [Article including fingers extraction](https://www.researchgate.net/profile/Yousra_Ben_Jemaa/publication/225149336_Hand_Localization_and_Fingers_Features_Extraction_Application_to_Digit_Recognition_in_Sign_Language/links/0c96053217fcab0242000000/Hand-Localization-and-Fingers-Features-Extraction-Application-to-Digit-Recognition-in-Sign-Language.pdf)
 - dont work with changing light conditions and skin colors
 - Histogram tends are more accurate and takes into account current light conditions

**4. Hand recognition**
 1. Image classification: (2)
    - Klassifikator verwenden: empfängt Input Bild, gibt Wahrscheinlichkeit zurück
    - jeder klassifikator für neuronale Netzte der auf einen Datensatz trainiert wurde, welcher als Hände gekennzeichnete Bilder enthält
 2. Hand detection: (1)
    - Objekterkennungsaufgabe: verschied. Objekte auf dem Bild und Positionen werden ausgegeben
    - Erkennungsnetzwerk verwenden: R-CNN, Fast R-CNN, Faster R-CNN, YOLO and SSD
    - Erkennungsnetzwerk mit Basisnetzwerk verwenden (Vorraussetzung: vorgefertigtes Model und Hand-Datensatz (1000 Bilder, Beschriftung der Grundwahrheit))
    - letzte Ebene des Models neu trainieren mit eigenen Daten
 3. Gesture detection
    - End-to-end-training in neuronal network with dataset of hand gestures
 4. Keypoint detection
    - Posedetector (OpenPose [attention: using this for hands ....)
    - Openpose: 125 Keypoints between body, face, feets and hands (hand: 21 Keypoints; 4 each finger, 1 HANDGELENK)
    - Victor Dibia-Handdetector with OpenPose keypoint detection
 5. 3D keypoint detection
   - trained neuronal network to lern the relationship between 3d-pose and 2d-pose