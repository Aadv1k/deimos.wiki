To better understand all the section which follow, let's understand a filter or a function in the context of Computer Vision. **Convolution** is a function which takes in an image, and a kernel size; think of this kernel size as an area of pixels in the image. The function will iterate through each pixel and  will apply said computation on the set of pixels contained within the kernel, this would mean that a 3x3 kernel would encapsulate the current pixel, and eight other neighbouring pixels. 

> **Note**
> I will use pixels and array of integers interchangeably, when I say pixel it always implies it encapulates three integers for RGB (for most cases)
 
## Smoothing functions
 
With that out of the way, a smoothing function is one such convolution which serves to reduce the amount of extraneous information or **noise** within the image, Smoothing functions come in various shapes and forms.

## Box (Mean) filter

> Here is the Mean or Box filter (at the right)
 
<div style="display: flex; gap: .3rem; margin-block: .5rem;">
  <img src="./images/img1.jpg" alt="original flowers" style="display: block; width: 50%"/>
  <img src="./images/img1-mean-9.png" alt="blurred flowers" style="display: block; width: 50%;"/>
</div>

But what the heck is mean filter? will it tell me to shut up? Well no, it implies the **mathematical mean**

$$\bar{x} = \frac{1}{n} \sum_{i=1}^{n} x_i$$

or a less obtuse way to imply the same

```
SUM(array)/LENGTH(array)
```

So mean filter works by assigining the current pixel to the mean of all it's sorrounding pixels, which effectively results in a blurring effect.

### Implementation

The Box (Mean) filter is implemented at [smoothing/box.c](https://github.com/Aadv1k/cv.c/blob/master/smoothing/box.c#L24), Let's take a deeper look at it

```c
void cv_apply_box_filter(Image * img, int kernSize) {
  /* ... */

  for (int i = 0; i < height; i++) {
    for (int j = 0; j < width; j++) {
      unsigned char R = compute_mean_for_channel(img, kernSize, j, i, 0);
      unsigned char G = compute_mean_for_channel(img, kernSize, j, i, 1);
      unsigned char B = compute_mean_for_channel(img, kernSize, j, i, 2);

      tempBytes[(i * width + j) * ch + 0] = R;
      tempBytes[(i * width + j) * ch + 1] = G;
      tempBytes[(i * width + j) * ch + 2] = B;
    }
  }

  /* ... */
}
```

As expected we loop through every pixel, more specifically every channel within the image, and for each we compute their mean, we can do via a simple function 

```c
unsigned char compute_mean_for_channel(Image * img, int size, int x, int y, int c) {

  /* ... */

  for (int i = 0; i < size; i++) {
    for (int j = 0; j < size; j++) {
      sum += img->bytes[((y + i) * img->width + j + x) * img->channels + c];
      count++;
    }
  }

  /* ... */

  return sum / count;
}
```

My apologies if this code isn't very clear, all we doing is for the index provided, we sum up the next N values to it's right and below (where N = kernSize = size).

### Cons

Despite its simplicity and usefulness in certain scenarios, the Mean Filter has some limitations:

- The Mean Filter is quite dumb, in the sense it can't distinguish sharper features within the image as relevant, it instead applies a uniform blur over the entire image 
- It is computationally inefficient, with a time complexity of O(N ^ SIZE) where N is the length of image and SIZE is the kernel 

### Conclusion

In the next module we will further discuss other smoothing functions
