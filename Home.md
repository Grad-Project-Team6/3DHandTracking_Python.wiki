# Monocam 3D Hand Motion Control for Virtual Environment in PCs

## 0. Description of Product

Monocam 3D Hand Motion Control’ module is a technology that enables users to interact with virtual environments in PCs using hand gestures. It is a compact and efficient module that can be easily integrated into PCs to create an immersive and interactive experience for users.

This technology uses computer vision algorithms to track the movements of the user's hands in real-time. It captures the movements of the hand and translates them into coordinates for the virtual environment. This allows users to interact with objects in the virtual space, navigate menus, and perform other tasks using hand gestures.

One of the key advantages of the Monocam 3D handtracking module is its universal adaptness. It is capable of tracking the movements of the hand without any other sensors than monocams(like webcams), which makes it ideal to apply to virtual environments even with equipment that are widly and already used.

The Monocam 3D handtracking module is compatible with a range of software, including games, simulations, and training programs. It can be used in a variety of industries, including gaming, education, healthcare, and engineering. Just with ordinary webcams.

In conclusion, the Monocam 3D handtracking module is a technology that has the potential to revolutionize the way we interact with PCs. This technology will bring widespread adoption of virtual environments.

## 1. Development Description

describtion of codes and how we done it.

---

### 1.1. How to Recognize & Get Coordinates of a Hand?

To detect hands via camera, we adopted the computer vision package called cvzone, which use OpenCV and Mediapipe libraries at the core. By this approach, we could optain hand joints’s coordinates.

```python
import cv2
import numpy as np
from cvzone.HandTrackingModule import HandDetector

# Hand Detector
detector = HandDetector(maxHands=1, detectionCon=0.8)

hands, img = detector.findHands(img)
```

![Untitled](Monocam%203D%20Hand%20Motion%20Control%20for%20Virtual%20Environ%204b5e7161c0f149dfa5cea677afed61f7/Untitled.png)

---

### 1.2. How To Get Distance with Monocam

Initially, we employed stationary reference points in our hands.

![Mediapipe based finger & hand coordinate numbers](Monocam%203D%20Hand%20Motion%20Control%20for%20Virtual%20Environ%204b5e7161c0f149dfa5cea677afed61f7/Untitled%201.png)

Mediapipe based finger & hand coordinate numbers

The distance between point_0 and point_5 remains nearly constant. Based on this fact, we devised an algorithm to estimate distances.

```python
#Find Funtion
#x is the raw distance y is the value in cm
x = [300, 245, 200, 170, 145, 130, 112, 103, 93, 87, 80, 75, 70, 67, 62, 59, 57]
y = [20, 25, 30, 35, 40, 45, 50, 55, 60, 65, 70, 75, 80, 85, 90, 95, 100]
coff = np.polyfit(x, y, 2) # y = Ax^2 + Bx + C
```

```python
#x, y are an example of coordinates
distance = int(math.sqrt((y2 - y1) ** 2 + (x2 - x1) ** 2))
        A, B, C = coff
        distanceCM = A*distance**2 + B*distance + C
```

       

First, we obtained the “raw distance” perceived by the camera from a reference distance (we chose 20cm). Then aligned those coordinates with the actual length. Subsequently, we created a regression function based on this ratio for different distances. Using this regression function, we were able to measure the distance of the hand.

---

### 1.3. How to Get Coordinates transferred to Unity

We established communication through socket programming to integrate with Unity, enabling us to send hand coordinates in real-time.

```python
import socket
# communication
sock = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
serverAddressPort = ("Address", port#)
...
# send thru port
sock.sendto(str.encode(str(data)), serverAddressPort)
```

```csharp
using UnityEngine;
using System;
using System.Text;
using System.Net;
using System.Net.Sockets;
using System.Threading;

public class UDPReceive : MonoBehaviour
{
    Thread receiveThread;
    UdpClient client;
    public int port = 2022;
    public bool startReceiving = true;
    public bool printToConsole = false;
    public string data;

    public void Start()
    {
        receiveThread = new Thread(new ThreadStart(ReceiveData));
        receiveThread.IsBackground = true;
        receiveThread.Start();
    }

    //receive Thread
    private void ReceiveData()
    {
        client = new UdpClient(port);
        while(startReceiving){
            try{
                IPEndPoint anyIP = new IPEndPoint(IPAddress.Any, 0);
                byte[] dataByte = client.Receive(ref anyIP);
                data = Encoding.UTF8.GetString(dataByte);
                
                if (printToConsole){print(data);}
            }catch(Exception err){
                print(err.ToString());
            }
        }
    }
}
```

       

After receiving the coordinates, we underwent a conversion process to transform them into a format and variable type suitable for representation in Unity. We allocated these coordinates to individual sphere objects, enabling their visualization within the Unity environment.

```csharp
using System.Collections;
using System.Collections.Generic;
using UnityEngine;

public class HandTracking : MonoBehaviour
{
    public UDPReceive udpReceive;
    public GameObject[] handPoints;
    // Start is called before the first frame update
    void Start()
    {
        
    }

    // Update is called once per frame
    void Update()
    {
        string data = udpReceive.data;
        
        data = data.Remove(0, 1);
        data = data.Remove(data.Length-1, 1);
        // print(data);
        string[] points = data.Split(',');
        print(points[0]);

        for( int i = 0; i<21; i++){
            float x = 5 - float.Parse(points[i * 3])/100;
            float y = float.Parse(points[i * 3 + 1])/100;
            float z = float.Parse(points[i * 3 + 2])/100;

            handPoints[i].transform.localPosition = new Vector3(x,y,z);

        }
    }
}
```

---

## 2. Demonstrations

brief video demonstrations

---

### 2.1. Prototype

One of the unexpected problems we encountered, was that as an object approached the camera, its size was measured significantly larger, and movement of z-axis was unable.

[no distance.mp4](Monocam%203D%20Hand%20Motion%20Control%20for%20Virtual%20Environ%204b5e7161c0f149dfa5cea677afed61f7/no_distance.mp4)

To address this issue, we made an algorithm for size variations based on distance. We proportionally reduced the size of the hand based on the measured distance.

```python
# x coord's center
x_center = sum([coord[0] for coord in lmList]) / len(lmList)

# y coord's center
y_center = sum([coord[1] for coord in lmList]) / len(lmList)

# z coord's center
z_center = sum([coord[2] for coord in lmList]) / len(lmList)

#Racio R 
if hand_length < 0:
    R = distance / 38
else:
    R = 1

# new coord
for coord in lmList:
    x_new = x_center + R * (coord[0] - x_center)
    y_new = height - (y_center + R * (coord[1] - y_center))
    z_new = z_center + R * (coord[2] - z_center) - distance * 5 + 500
```

Additionally, We considered the entire hand as a single shape and determined its position based on the movement of the object relative to the center point, creating the illusion of the hand moving in a 3D space while maintaining accurate size measurements.

---

### 2.2. Changed Demo

Although not perfect, it is clear that the size variation has significantly reduced, and the hand's movement along the z-axis based on distance has become possible.

[with distance.mp4](Monocam%203D%20Hand%20Motion%20Control%20for%20Virtual%20Environ%204b5e7161c0f149dfa5cea677afed61f7/with_distance.mp4)

---

### 2.3. Application

We created various objects such as switches, buttons, and sphere objects to test the potential applications of our product. These objects allowed us to explore interactive scenarios where users could manipulate virtual elements using hand gestures.

[interaction.mp4](Monocam%203D%20Hand%20Motion%20Control%20for%20Virtual%20Environ%204b5e7161c0f149dfa5cea677afed61f7/interaction.mp4)

---

## 3. Future Plans

---

For achieving more precise distance recognition, transitioning from regression-based methods to a deep learning model seems necessary.

Furthermore, it is necessary to enhance the algorithm for scaling the hand's size on the screen based on the distance value from the camera. This improvement aims to achieve a more natural and seamless adjustment of the hand's size, ensuring a realistic representation on the display.

Finally, it appears necessary to explore methods to improve the performance in terms of reducing camera frame drop rate(or increasing frame rate) and addressing the noise and speed degradation during the preprocessing of detected coordinates. This improvement could involve implementing techniques such as noise reduction algorithms, optimizing computational efficiency, and utilizing hardware acceleration to mitigate these issues and enhance the overall system performance.

---

## 4. Marketing Plan

### Applicable Market Segments:

---

#### 1. **Gaming & Metaverse Experience:**

With the ability to control and play games using hands instead of a mouse, it provides a more convenient and intuitive gaming experience. The absence of additional hardware requirements makes it more accessible for gamers.

![[https://www.protocol.com/bulletins/meta-oculus-studios-game-developer](https://www.protocol.com/bulletins/meta-oculus-studios-game-developer)](Monocam%203D%20Hand%20Motion%20Control%20for%20Virtual%20Environ%204b5e7161c0f149dfa5cea677afed61f7/Untitled%202.png)

[https://www.protocol.com/bulletins/meta-oculus-studios-game-developer](https://www.protocol.com/bulletins/meta-oculus-studios-game-developer)

Indeed, the introduction and adoption of such technology can bring vitality to the virtual reality (VR), and augmented reality (AR)(we will call it “Meteverse”). By eliminating the need for expensive dedicated hardware and relying on existing camera-equipped devices, this technology can serve as a solution to make the metaverse more accessible to a wider audience, accelerating their adoption and bringing these immersive technologies closer to mainstream use.

![Apple Vision Pro (image credit : Apple)](Monocam%203D%20Hand%20Motion%20Control%20for%20Virtual%20Environ%204b5e7161c0f149dfa5cea677afed61f7/Untitled%203.png)

Apple Vision Pro (image credit : Apple)

---

#### 2. **Modeling :**

If hand gestures are used for manipulating and interacting with models, it can offer a more intuitive and efficient workflow, potentially increasing productivity in modeling tasks.

![[https://www.youtube.com/watch?v=xH9MNcjYQgA](https://www.youtube.com/watch?v=xH9MNcjYQgA)](Monocam%203D%20Hand%20Motion%20Control%20for%20Virtual%20Environ%204b5e7161c0f149dfa5cea677afed61f7/Untitled%204.png)

[https://www.youtube.com/watch?v=xH9MNcjYQgA](https://www.youtube.com/watch?v=xH9MNcjYQgA)

---

#### 3. **Computing Paradigm :**

Similar to how the computing paradigm has shifted from traditional mouse and keyboard to virtual keyboards and touch screens, a computing paradigm can now be shifted to ‘hands’. This could enable computing tasks without the need for separate hardware, providing more flexibility and accessibility.

![[https://www.cgrecord.net/2013/04/iron-man-ii-hologram-suits.html](https://www.cgrecord.net/2013/04/iron-man-ii-hologram-suits.html)](Monocam%203D%20Hand%20Motion%20Control%20for%20Virtual%20Environ%204b5e7161c0f149dfa5cea677afed61f7/Untitled%205.png)

[https://www.cgrecord.net/2013/04/iron-man-ii-hologram-suits.html](https://www.cgrecord.net/2013/04/iron-man-ii-hologram-suits.html)

---

### Marketing Plan

---

#### 1. Introduce Various Tools :

The development of specialized tools for popular software applications, such as AutoCAD, Steam, and Adobe Photoshop, can evoke a sense of fascination among users, thereby showcasing the advancements in technology. 

Additionally, the creating a motion controllers for each computer operating system, enabling users to execute clicks and input commands through hand movements, will promise an avenue for further research and innovation.

#### 2. Make “Metaverse” with this Technology :

In order to overcome the difficulties of existing metaverse platforms, it is crucial to create virtual spaces that facilitate interaction among users, similar to social networking sites (SNS). By integrating this technology into the metaverse, which I believe will become the next-generation SNS, a significant number of users can be attracted to its usage. This approach ensures that the metaverse evolves into a more accessible and engaging platform compared to the current state.