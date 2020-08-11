What if we need to capture the dense optical flow between two images? We only need the following code:

```python
import cv2
from opencv_flow import OpticFlow

of = OpticFLow(mode = 'pcaflow')

img1 = cv2.imread('test/1.jpg')
img2 = cv2.imread('test/2.jpg')
flow = of.getflow(img1, img2)
```
Suppose the size of img1 and img2 is (256, 256, 3), then the output flow size is (256, 256, 2)。
If we need to visualize flow (turn flow into image), we need to input the following code:
```
flow2img = of.show_flow_hsv(flow)
cv2.imshow('flow', flow2img)
cv2.waitKey(0)
```
