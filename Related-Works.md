# 1. Areas of application of gesture recognition (not only hand gestures)
- developing aids for the hearing impaired
- enabling very young children to interact with computers
- designing techniques for forensic identification
- recognizing sign language
- medically monitoring patients' emotional states or stress levels
- lie detection
- navigating and/or manipulating in virtual environments
- communicating in video conferencing
- distance learning/tele-teaching assistance
- monitoring automobile drivers' alertness/drowsiness levels

_S. Mitra and T. Acharya, "Gesture Recognition: A Survey," in IEEE Transactions on Systems, Man, and Cybernetics, Part C (Applications and Reviews), vol. 37, no. 3, pp. 311-324, May 2007, doi: 10.1109/TSMCC.2007.893280._

# 2. Related works from company's
## 2.1 Project Soli from Google ([Project Soli Youtube video](https://www.youtube.com/watch?v=0QNiZfSsPc0&list=PLyDUTAQn7hKbzpB6d2aScJm8vCrPVAtMb&index=2&t=1s))

![Soli](https://images.squarespace-cdn.com/content/5438bd1be4b0446f6692b906/1433988961257-YSVSS8FAKD17IO3J4PU7/image-asset.png?content-type=image%2Fpng)

- interaction sensor; recognizes **dynamic** hand/fingers gestures
- using **radar technology**
- track sub-millimeter motions at high speed and accuracy
- fits onto a chip, can be used in different devices like smartphone, tablet, smartwatch, headphones, ...

## 2.2 DJI Spark Drone Alpine ([DJI Spark Drone Alpine Youtube video](https://www.youtube.com/watch?v=jGPsSESuH90&list=PLyDUTAQn7hKbzpB6d2aScJm8vCrPVAtMb&index=4&t=8s))

![Drohne](https://www.drohnen.de/wp-content/uploads/2017/05/IMG_2967.jpg)

- face detection and **static** hand gesture control
- using a **camera**

## 2.3 7-er, 5-er and 3-er BMW gesture control ([3-er BMW gesture control Youtube video](https://www.youtube.com/watch?v=cq-NGCpyEM8&list=PLyDUTAQn7hKbzpB6d2aScJm8vCrPVAtMb&index=4))

![BMW](https://cdn.bimmertoday.de/wp-content/uploads/BMW-iDrive-2015-CES-Touchscreen-Display-Gestensteuerung-06.jpg)

- sensor is on the interior rearview mirror
- recognizes **dynamic** finger position
- you can add gestures

## 2.4 Xbox 360 Kinect ([Xbox 360 Kincet Youtube video](https://www.youtube.com/watch?v=oyjNqksc-m8&list=PLyDUTAQn7hKbzpB6d2aScJm8vCrPVAtMb&index=17))

![BMW](https://images-na.ssl-images-amazon.com/images/I/31pypkkCMZL.jpg)

- full-body tracking
- recognize the body and mirror the movements in the game

# 3. Tools for hand gesture recognition
## 3.1 Hidden Markov Model (HMM) ([IEE article](https://ieeexplore.ieee.org/document/223161))
- **Human action** recognition method
- characterized by its learning capability and time-scale invariability
- recognition rates of sports scenes are higher than 90%
- recognition rate was improved by mixing the data from two subjects for learning
- deals with **2D images** but can be extended to 3D object using aspect graphs in assigning symbols
- **applicability to multi-modal time-sequential pattern recognition** (sensor fusion problems)
- **number of states and structure of HMM must be predefined** (different to FSM below); well-aligned data segments are required
- Process:
1. one set of **time-sequential images** is transformed into an **image feature vector sequence** 
2. the sequence is converted into a **symbol sequence** by vector quantization
3. the parameters (one per category) will be **assign in learning human action categories**
4. After recognizing an observed sequence, the **best matches for this sequence will be choosen** (calculates the combined probability of the membership, compares the probability with a threshold, and decides whether the data is accepted or rejected)
- Usage:
  - finding shoplifters in department stores
  - dangerous behavior in kindergarten
  - recognize words by analyzing sound and height of lip data

_J. Yamato, J. Ohya and K. Ishii, "Recognizing human action in time-sequential images using hidden Markov model," Proceedings 1992 IEEE Computer Society Conference on Computer Vision and Pattern Recognition, Champaign, IL, USA, **1992**, pp. 379-385, doi: 10.1109/CVPR.1992.223161._

## 3.2 Condensation Algorithm ([SpringerLink article](https://rd.springer.com/article/10.1023%2FA%3A1008078328650))
_Isard, M., Blake, A. CONDENSATION—Conditional Density Propagation for Visual Tracking. International Journal of Computer Vision 29, 5–28 (1998). https://doi.org/10.1023/A:1008078328650_

## 3.3 Finite State Machines (FSMs) ([IEE article](https://ieeexplore.ieee.org/document/840667))
- **state based** to gesture learning and recognition
- **2D images**
- **real-time on-line performance** through the computational efficient of the recognizer
- **segments ans aligns the training data and produces the gesture model at once** (different to HMM above)
- reduces the computation complexity (in comparison to HMM) by **associating each state with a threshold that learned from data, recognition is done based on the data at current point in time and the context indormation that is stored in the FSM**
- publisher are currently working on a unsupervised model construction method to make training simpler and better
- Prozess:
1. gesture defining: an ordered sequence of states in spatial-temporal space by using spatial clustering and temporal alignment
2. position of the centers of the head and both hands of the user are used as features (located by a color based tracking method)
3. Training data of a given gesture to learn the spatial information
4. group this data into segments that are automatically aligned temporally (temporal information further to build a Finite State Machine recognizer)
5. each gesture has a FSM to the temporal information
- Program/Algorithm:
  - each state sequence is a FSM recognizer for a gesture
1. stage sequence:
    - spatial and temporal information of data are decoupled
    - algorithm learns the distribution of data via **dynamic k-means clustering** (only spatial information)
    - result: provides support of data segmentation and alignment
2. stage sequence:
    - temporary information is learned from aligned data segments
    - spatial data is updated
3. stage sequence:
    - represents the gesture
- Usage:
    - (in this case) an experimental system that plays a game of "Simon Says" with the user

_Pengyu Hong, M. Turk and T. S. Huang, "Gesture modeling and recognition using finite state machines," Proceedings Fourth IEEE International Conference on Automatic Face and Gesture Recognition (Cat. No. PR00580), Grenoble, France, **2000**, pp. 410-415, doi: 10.1109/AFGR.2000.840667._

## 3.4 Connectionist Approach to Hand Gesture Recognition 
- Time Delay Neural Network 

## 3.5 Motion Trajectories ([SpringerLink article](https://rd.springer.com/chapter/10.1007/978-1-4615-1423-7_3))
- for **extracting and classifying two-dimensional** motions
- using a **time-delay neuronal network**
- Process/Algorithm:
  1. performing a **micrscale** to generate homogeneous regions in each frame
  2. regions between consecutive frames are then matched to obtain two-view correspondences
  3. defining pixel matches by computing affine transformations from each pair of corresponding regions
  4. concatenating (verketten) pixel matches over consecutive image pairs to obtain pixel-level motion trajectories across image sequence
  5. Motion pattern are learned from extracted trajectories using a time-delay neuronal network


_Yang MH., Ahuja N. (**2001**) Recognizing Hand Gestures Using Motion Trajectories. In: Face Detection and Gesture Recognition for Human-Computer Interaction. The International Series in Video Computing, vol 1. Springer, Boston, MA_
