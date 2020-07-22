# areas of application of gesture recognition (not only hand gestures)
* developing aids for the hearing impaired
* enabling very young children to interact with computers
* designing techniques for forensic identification
* recognizing sign language
* medically monitoring patients' emotional states or stress levels
* lie detection
* navigating and/or manipulating in virtual environments
* communicating in video conferencing
* distance learning/tele-teaching assistance
* monitoring automobile drivers' alertness/drowsiness levels

_S. Mitra and T. Acharya, "Gesture Recognition: A Survey," in IEEE Transactions on Systems, Man, and Cybernetics, Part C (Applications and Reviews), vol. 37, no. 3, pp. 311-324, May 2007, doi: 10.1109/TSMCC.2007.893280._

# related works from company's
## Project Soli from Google ([Project Soli Youtube video](https://www.youtube.com/watch?v=0QNiZfSsPc0&list=PLyDUTAQn7hKbzpB6d2aScJm8vCrPVAtMb&index=2&t=1s))
* interaction sensor; recognizes **dynamic** hand/fingers gestures
* using **radar technology**
* track sub-millimeter motions at high speed and accuracy
* fits onto a chip, can be used in different devices like smartphone, tablet, smartwatch, headphones, ...

## DJI Spark Drone Alpine ([DJI Spark Drone Alpine Youtube video](https://www.youtube.com/watch?v=jGPsSESuH90&list=PLyDUTAQn7hKbzpB6d2aScJm8vCrPVAtMb&index=4&t=8s))
* face detection and **static** hand gesture control
* using a **camera**

## 7-er, 5-er and 3-er BMW gesture control ([3-er BMW gesture control Youtube video](https://www.youtube.com/watch?v=cq-NGCpyEM8&list=PLyDUTAQn7hKbzpB6d2aScJm8vCrPVAtMb&index=4))
* sensor is on the interior rearview mirror
* recognizes **dynamic** finger position
* you can add gestures

## Xbox 360 Kinect ([Xbox 360 Kincet Youtube video](https://www.youtube.com/watch?v=oyjNqksc-m8&list=PLyDUTAQn7hKbzpB6d2aScJm8vCrPVAtMb&index=17))
* full-body tracking
* recognize the body and mirror the movements in the game

# Tools for hand gesture recognition
## Hidden Markov Model (HMM) ([IEE article](https://ieeexplore.ieee.org/document/223161))
- **Human action** recognition method
- characterized by its learning capability and time-scale invariability
- recognition rates of sports scenes are higher than 90%
- recognition rate was improved by mixing the data from two subjects for learning
- deals with **2D images** but can be extended to 3D object using aspect graphs in assigning symbols
- **applicability to multi-modal time-sequential pattern recognition** (sensor fusion problems)
- Process:
> 1. one set of **time-sequential images** is transformed into an **image feature vector sequence** 
> 2. the sequence is converted into a **symbol sequence** by vector quantization
> 3. the parameters (one per category) will be **assign in learning human action categories**
> 4. After recognizing an observed sequence, the **best matches for this sequence will be choosen**
- Usage:
> - finding shoplifters in department stores
> - dangerous behavior in kindergarten
> - recognize words by analyzing sound and height of lip data

_J. Yamato, J. Ohya and K. Ishii, "Recognizing human action in time-sequential images using hidden Markov model," Proceedings 1992 IEEE Computer Society Conference on Computer Vision and Pattern Recognition, Champaign, IL, USA, 1992, pp. 379-385, doi: 10.1109/CVPR.1992.223161._
## Condensation Algorithm ([SpringerLink article](https://rd.springer.com/article/10.1023%2FA%3A1008078328650))
_Isard, M., Blake, A. CONDENSATION—Conditional Density Propagation for Visual Tracking. International Journal of Computer Vision 29, 5–28 (1998). https://doi.org/10.1023/A:1008078328650_
## Finite State Machines (FSMs) ([IEE article](https://ieeexplore.ieee.org/document/840667))
_Pengyu Hong, M. Turk and T. S. Huang, "Gesture modeling and recognition using finite state machines," Proceedings Fourth IEEE International Conference on Automatic Face and Gesture Recognition (Cat. No. PR00580), Grenoble, France, 2000, pp. 410-415, doi: 10.1109/AFGR.2000.840667._
## Connectionist Approach to Hand Gesture Recognition ([SpringerLink article](https://rd.springer.com/chapter/10.1007/978-1-4615-1423-7_3))
* Time Delay Neural Network 

_Yang MH., Ahuja N. (2001) Recognizing Hand Gestures Using Motion Trajectories. In: Face Detection and Gesture Recognition for Human-Computer Interaction. The International Series in Video Computing, vol 1. Springer, Boston, MA_
