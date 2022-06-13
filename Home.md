# Introduction

A flight data recorder (FDR) (also called ADR- accident data recorder) is an electronic device used to record any instructions sent to any electronic system on an aircraft. It is a device that records specific aircraft performance parameters. FDR is used for accident investigation as for analysing air safety issues, material degradation and engine performance. Nowadays, black boxes aren’t just taking flight their technology is now being implemented in cars as well. This type of system can also be implemented in automobile vehicles. Studies have shown that young drivers are involved in about 40% of all accidents. Car black boxes provide an ideal solution for young drivers below the age of 25 who are at increased risk of getting involved in an accident. With a car black box, parents can easily monitor their child’s driving style and habits over the computer. They will no longer have to worry whether their child is driving carefully or not, or teach their children to drive safely before the worst happens. Also, these are built to keep in mind insurance companies as they can recreate the crash time situation with the help of the stored data. In this system, the data is the most important unit so there is a facility to store data on the cloud as well as on an SD card i.e. in case the data is lost we can retrieve it from the cloud.

## Basic communication paradigm:

<br/>

<p align="center">
  <img src="images/041005b06c6df270d93838da7584970c.png">
</p>

<br/>

The data from the car is retrieved via an OBD scanner which includes the readings of various sensors of the car. The central processing unit of the system is Raspberry pi which interfaces all other devices used in the system (OBD, GPS etc.). After retrieving data from the car it is stored in the data logger. GPS is used to monitor the car's position and directly interfaced with the CPU. An accelerometer is used to measure steering position and interfaced with the CPU using GPIO. Wi-Fi is used to provide an internet connection so that data can be stored in the cloud. Some of the sensor's reading is taken directly as they are not present in the car like the Impact sensor and Vibration sensor. The impact sensor gives the reading of the force with which the car crashed. A vibration sensor is used to detect the vibration in the car.

## Motivation

The project Black Box was inspired by the real accidental data recorder used in flights. The idea was to implement the same technology in automobiles since there is no such feature or device available for them. Hence, it was decided to make a device which can record data at the time of the crash as it does in flights so that the recorded data can be used to reform the conditions at the time of the crash.

The target is to create a device for automobiles which can recreate a crash time situation. As we observe in day-to-day life that most people are involved in car accidents and there is no such device like BLACK BOX in flights which can record crash time information so we thought there is a need to create a device like this. Since this type of device is used in flights which is very costly, the target industry is automobiles so the EDR for automobiles should cheap and affordable. This device is beneficial for insurance companies as they can recreate the crash time situation with the help of stored data and can release claims faster. It is also beneficial for parents whose children are involved in rash driving as they can monitor their driving with the data stored on the cloud. Also, it is helpful for police to recreate crash time situations and to find the real culprit.

## BLOCK DIAGRAM

The Block diagram and interfacing between various components of Black Box system

<br/>

<p align="center">
  <img src="images/8d62ad23d426d3013aa325467e00d260.png">
</p>

<br/>
<br/>


## FLOW CHART

### Flow chart for interfacing and data storage


<br/>

<p align="center">
  <img src="images/f8220c22e3d4dee0dc5ff72c74012f05.png">
</p>

<p align="center">
  <img src="images/30e1eeadc839b4359ab618a900f5a68a.png">
</p>

<br/>
<br/>


## Flow chart for Cloud storage thread

<br/>

<p align="center">
  <img src="images/0eb14f04b3556a339c94c0d279612988.png">
</p>

<br/>
<br/>

## Applications

-   This product is capable of recording various vehicle parameters which will help police in investigation in case of an accident.
-   This product will help Insurance companies to filter out any fraud complaints and process legit claims faster providing better services to their customers.
-   This product will particularly be valuable when no witnesses are present at the scene of the accident and each driver has their version of stories.
-   Inbuilt GPS may help user to track their vehicles in case it’s stolen.
-   Real-time monitoring of engine performance.
-   Parents can easily monitor their child’s driving style and habits.
-   Data will be secure even if Black Box is destroyed.

## Scope of future enhancements

This technology can be further evolved to the next stage by further adding various sensors such as

-   Alcoholic sensor to detect drink and driving cases.
-   Since the device has net connectivity available, it can support a remote ignition locking system against thefts.
-   The Black Box may communicate with the user using an AI-based system to tell them the condition of their vehicle, remind them of the next service date; warn them not to drive rashly etc...
-   A windshield camera may also be implemented which would be the biggest asset to this project.

## Prototype Illustrations:

**A)**

<p align="center">
  <img src="images/e6bf31870123999e85e8957671828228.jpeg">
</p>

<br/>
<br/>

**B)**

<p align="center">
  <img src="images/4ba5479e8fb5e85b50eae9bade861670.jpeg">
</p>

<br/>
<br/>

**C)**

<p align="center">
  <img src="images/813f95a2e8c8589f319b5fe85e010c29.jpeg">
</p>

<br/>
<br/>

## Data Representation

<br/>

<p align="center">
  <img src="images/d2fdec2b380311a8cdd6b5741b138162.png">
</p>

<br/>
<br/>