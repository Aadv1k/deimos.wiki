# Computer Vision 404

This folder contains whatever I have learnt so far building this repository, primarily as a reference to myself. Feel free to use this to aid you in your process.

## Introduction

Computer vision is an umbrella term that encapsulates several complex topics, but to distill it simply, it is about "how a computer sees the world." Any visual data, whether from an image or a video, is essentially a series of pixels, where each pixel represents an RGB value (or HSL, RGBA), and each integer holds a value between 0 and 255, describing the intensity of the color channel it represents. So with this, it would not be wrong to say that an image is essentially a grid of pixels, and computer vision involves processing and analyzing this grid to make sense of the visual information it contains.

```
Image {
  Data      = 255, 0, 128
              0, 128, 255
              128, 255, 0 
              64, 192, 128 
              128, 64, 192
  Width     = 30
  Height    = 30
  Channels  = 3
}
```

And through this abstract representation we can essentially describe any image possible (in this case videos would basically be series of images). So to conclude, Computer vision essentially consists of applying mathematical transformations on a matrix of integers.

## Scope and Utility

From the clever filters in Photoshop to complex real time "spatial" computing (AR/VR), the key to it all is a little bit of math and bit wizardry. Blurring is the pillar of avoiding copyright infringement and taking dramatic selfies, There are several ways to go about implementing it, we will delve further into it in the next section


