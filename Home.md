Welcome to the cv2filters wiki!

# Example

```python
from cv2filters import Filters
import cv2

filters = Filters()

image = cv2.imread('./img.jpg')

# image = filters.read_image('/Users/Desktop/testing/images/img.png')

image = filters.blur(image, kernal_size=(101, 101))
cv2.imwrite('blur.jpg', image)

image = filters.detect_edges(image)
cv2.imwrite('edge.jpg', image)

image = filters.crop_image(image, 10, 12, 100, 120)
cv2.imwrite('crop.jpg', image)

image = filters.bilateral_filter(image, d=12, sigma_color=150)
cv2.imwrite('bilateral.jpg', image)

image = filters.closing(image, iterations=3)
cv2.imwrite('closing.jpg', image)

image = filters.convert_to_grayscale(image)
cv2.imwrite('grayscale.jpg', image)

image = filters.dilation(image)
cv2.imwrite('dilation.jpg', image)

image = filters.erosion(image)
cv2.imwrite('erosion.jpg', image)

image = filters.flip_image(image, flip_code=1)
cv2.imwrite('flip.jpg', image)

image = filters.highlight_box(image, [100, 250, 300, 500])
cv2.imwrite('highlight.jpg', image)

image = filters.image_segmentation(image)
cv2.imwrite('segmentation.jpg', image)

image = filters.increase_brightness(image)
cv2.imwrite('brightness.jpg', image)

image = filters.morphological_opening(image)
cv2.imwrite('opening.jpg', image)

image = filters.resize_image(image, width=250, height=250)
cv2.imwrite('resize.jpg', image)

image = filters.rotate_image(image, angle=20)
cv2.imwrite('rotate.jpg', image)

image = filters.sobel_filter(image)
cv2.imwrite('sobel.jpg', image)

```
