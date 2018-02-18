## Table of Contents
* [Single Shot Detection (SSD)](#single-shot-detection-ssd)
* [Multi-Box Concept](#multi-box-concept)
* [Predicting Object Positions](#predicting-object-positions)
* [The Scale Problem](#the-scale-problem)

## Single Shot Detection (SSD)
There is a technique called Object Proposal that uses colours. For example: if an area has the same colours then chances are it is not an object. However, Single Shot Detection does not use the Object Proposal technique. Instead it looks at the image once and makes it's predictions from there.

![Single Shot Detection](https://acius.co.uk/wp-content/themes/acius/machine_learning/imgs/cv/ssd.png)

## Multi-Box Concept
Multi-Box Concept is used to break an image down into segments. Within these segments it creates boxes, think of each box as its own image. Single Shot Detection uses a Convolutional Neural Network that tries to identify if the image contains an object. In the below example, the red highlighted boxes have detected that there is a person there.

![Multi-Box Concept](https://acius.co.uk/wp-content/themes/acius/machine_learning/imgs/cv/multi-box.png)

When training the Single Shot Detection you have to input a rectangle with a tag to state that there is a person/object there.

## Predicting Object Positions
Using the ground truth and the training of images using the Single Shot Detection, the algorithm can predict where objects are located. Another factor to help this is in relation to the boxes that overlap each other. These show that there is a high probability of an object being there. 

Ground truth means that boxes are placed on the image to help with training the Single Shot Detection.

![Predicting Objects](https://acius.co.uk/wp-content/themes/acius/machine_learning/imgs/cv/predicting-objects.png)

Through training, two things happen:
* Each box will learn to better classify objects inside it, this uses the ground truth to assess this.
* The Single Shot Detection gets better at identifying the exact final output rectangle that should be created that 
  matches the ground truth.

## The Scale Problem
Sometimes there will be an object that is extremely large in the image and the Single Shot Detection may not pick this up within the largest size. However, as the Single Shot Detection goes through multiple sizes of the image and remembers the previous state, it may not detect the object within the largest size but it will detect it in smaller sizes.

The Single Shot Detection uses a Convolutional Neural Network to break down the image into layers and will use it through the Multi-Box Concept to determine the ground truth's position. All of this is done within one Convolutional Neural Network.