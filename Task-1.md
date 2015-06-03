<script type="text/javascript"
   src="http://cdn.mathjax.org/mathjax/latest/MathJax.js">
</script>

# Task-1
```python
import cv2
import numpy as np

img_color = cv2.imread('water_coins.jpg')

cv2.imshow('color', img_color)


gray = cv2.imread('water_coins.jpg',0)



ret, thresh = cv2.threshold(gray,0,125,cv2.THRESH_BINARY_INV+cv2.THRESH_OTSU)

cv2.imshow('thresh', thresh)

# noise removal
kernel = np.ones((3,3),np.uint8)
opening = cv2.morphologyEx(thresh,cv2.MORPH_OPEN,kernel, iterations = 3)

# sure background area
sure_bg = cv2.dilate(opening,kernel,iterations=1)



# Finding sure foreground area
dist_transform = cv2.distanceTransform(sure_bg,cv2.cv.CV_DIST_L2,cv2.cv.CV_DIST_MASK_PRECISE)
ret, sure_fg = cv2.threshold(dist_transform,0.7*dist_transform.max(),255,0)
dist_transform = np.uint8(dist_transform)
sure_fg= np.uint8(sure_fg)


contours, hr = cv2.findContours(sure_fg,cv2.RETR_TREE,cv2.CHAIN_APPROX_SIMPLE)


marker = np.zeros((gray.shape[0],gray.shape[1]),np.int32)
#cv2.drawContours(marker, contours, 2, 255, -1)

```

# latex

```tex
\sum_{x=0}^n f(x)
```
<img src="https://latex.codecogs.com/png.latex?{\sum_{x=0}^n f(x)}" alt="{mathcode}">
![img](http://latex.codecogs.com/png.latex?\begin{bmatrix}
    1 & 2 & 3 & 4 & 5 \\
    3 & 4 & 5 & 6 & 7
  \end{bmatrix})

$$

a

$$
:warning:

/play tada