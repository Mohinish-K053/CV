# Computer Vision Practical Experiments (Google Colab Ready)

This README contains 8 practical experiments for Computer Vision.  
Each experiment includes:

- Aim
- Algorithm
- Pseudocode
- Google Colab code
- Output description

All code is written in a simple format and can be executed in **Google Colab**.  
For every image-based experiment, the code includes an **image upload option**.

---

## Common Setup for Google Colab

Run this once before any experiment.

```python
!pip -q install opencv-python-headless matplotlib pillow scikit-image tensorflow torchvision
```

```python
from google.colab import files
uploaded = files.upload()
```

```python
import cv2
import numpy as np
import matplotlib.pyplot as plt
from PIL import Image
```

---

# 1. Image Acquisition, Sensing, and Sampling

## Aim
To understand image acquisition, sensing, and sampling for grayscale and color images.

## Algorithm
1. Upload an image and read it using OpenCV.
2. Convert the BGR image to RGB format and display it.
3. Print image shape and pixel value at position [100,100].
4. Convert the image to grayscale and display it.
5. Downsample the image by halving its dimensions using `cv2.resize`.
6. Upsample the image by doubling its dimensions using `cv2.resize`.
7. Display both downsampled and upsampled images.
8. Convert the image to HSV color space and display it.
9. Convert the image to YCbCr color space and display it.
10. Plot the grayscale histogram using `plt.hist`.

## Pseudocode
```
START
  Upload image → read with cv2.imread
  Convert BGR → RGB → display
  Print shape and pixel at [100,100]
  Convert → grayscale → display
  Downsample: resize to (W//2, H//2) → display
  Upsample: resize to (W*2, H*2) → display
  Convert → HSV → convert back to RGB → display
  Convert → YCbCr → convert back to RGB → display
  Plot grayscale histogram (256 bins)
END
```

## Code

```python
import cv2
import numpy as np
import matplotlib.pyplot as plt
from google.colab import files

uploaded = files.upload()
path = list(uploaded.keys())[0]

img = cv2.imread(path)
img_rgb = cv2.cvtColor(img, cv2.COLOR_BGR2RGB)

print("Original Color Image (RGB)")
plt.imshow(img_rgb)
plt.axis('off')
plt.show()

print("Shape:", img.shape)
print("Pixel [100,100]:", img[100,100])

gray = cv2.cvtColor(img, cv2.COLOR_BGR2GRAY)

print("Grayscale Image")
plt.imshow(gray, cmap='gray')
plt.axis('off')
plt.show()

small = cv2.resize(img_rgb, (img.shape[1]//2, img.shape[0]//2))
large = cv2.resize(img_rgb, (img.shape[1]*2, img.shape[0]*2))

print("Downsampled Image")
plt.imshow(small)
plt.axis('off')
plt.show()

print("Upsampled Image")
plt.imshow(large)
plt.axis('off')
plt.show()

hsv = cv2.cvtColor(img, cv2.COLOR_BGR2HSV)
ycbcr = cv2.cvtColor(img, cv2.COLOR_BGR2YCrCb)

print("HSV Image")
plt.imshow(cv2.cvtColor(hsv, cv2.COLOR_HSV2RGB))
plt.axis('off')
plt.show()

print("YCbCr Image")
plt.imshow(cv2.cvtColor(ycbcr, cv2.COLOR_YCrCb2RGB))
plt.axis('off')
plt.show()

print("Grayscale Histogram")
plt.hist(gray.ravel(), bins=256)
plt.show()
```

## Output
- Original color image
- Grayscale image
- Downsampled and upsampled images
- HSV and YCbCr images
- Grayscale histogram
- Shape and pixel values at [100,100]

---

# 2. Image Representation and Colour Space Conversion

## Aim
To load an image and convert it between RGB, HSV, and YCbCr color spaces.

## Algorithm
1. Upload an image and read it using OpenCV.
2. Convert the BGR image to RGB format and display it.
3. Print image shape and BGR pixel values at position [100,100].
4. Extract individual B, G, R channel values and print them.
5. Convert the image to HSV color space using `cv2.cvtColor`.
6. Display the HSV image by converting it back to RGB for visualization.
7. Print the HSV pixel value at position [100,100].
8. Convert the image to YCbCr color space using `cv2.cvtColor`.
9. Display the YCbCr image by converting it back to RGB for visualization.
10. Print the YCbCr pixel value at position [100,100].

## Pseudocode
```
START
  Upload image → read with cv2.imread
  Convert BGR → RGB → display
  Print shape and BGR pixel at [100,100]
  Extract b, g, r values → print each
  Convert BGR → HSV → display (HSV→RGB for view)
  Print HSV pixel at [100,100]
  Convert BGR → YCbCr → display (YCbCr→RGB for view)
  Print YCbCr pixel at [100,100]
END
```

## Code

```python
import cv2
import numpy as np
import matplotlib.pyplot as plt
from google.colab import files

uploaded = files.upload()
path = list(uploaded.keys())[0]

img = cv2.imread(path)
img_rgb = cv2.cvtColor(img, cv2.COLOR_BGR2RGB)

print("Original Image (RGB Format)")
plt.imshow(img_rgb)
plt.axis('off')
plt.show()

print("Image Shape:", img.shape)
print("Pixel at (100,100) [BGR]:", img[100,100])

b, g, r = img[100,100]
print("Blue:", b, "Green:", g, "Red:", r)

hsv = cv2.cvtColor(img, cv2.COLOR_BGR2HSV)

print("HSV Image")
plt.imshow(cv2.cvtColor(hsv, cv2.COLOR_HSV2RGB))
plt.axis('off')
plt.show()

print("Pixel at (100,100) in HSV:", hsv[100,100])

ycbcr = cv2.cvtColor(img, cv2.COLOR_BGR2YCrCb)

print("YCbCr Image")
plt.imshow(cv2.cvtColor(ycbcr, cv2.COLOR_YCrCb2RGB))
plt.axis('off')
plt.show()

print("Pixel at (100,100) in YCbCr:", ycbcr[100,100])
```

## Output
- RGB image
- HSV image
- YCbCr image
- BGR, HSV, and YCbCr pixel values at (100,100)

---

# 3. Gaussian Filter, Sobel, and Canny Edge Detection

## Aim
To apply Gaussian blur, Sobel edge detection, and Canny edge detection on an image.

## Algorithm
1. Upload an image and read it using OpenCV.
2. Convert the image to RGB for display and to grayscale for processing.
3. Apply Gaussian blur on the grayscale image with a 25×25 kernel.
4. Apply Sobel filter in the X direction using `cv2.Sobel` with CV_64F depth.
5. Apply Sobel filter in the Y direction using `cv2.Sobel` with CV_64F depth.
6. Compute the combined Sobel magnitude using `cv2.magnitude`.
7. Apply Canny edge detection with thresholds 100 and 200.
8. Display all four results (original, Gaussian, Sobel, Canny) in a 2×2 subplot.
9. Print a summary of what each filter does.

## Pseudocode
```
START
  Upload image → read with cv2.imread
  Convert BGR → RGB; Convert BGR → grayscale
  Apply GaussianBlur(gray, 25×25) → gaussian
  Apply Sobel(gray, X-direction) → sobelx
  Apply Sobel(gray, Y-direction) → sobely
  Compute magnitude(sobelx, sobely) → sobel
  Apply Canny(gray, 100, 200) → canny
  Plot: [original | gaussian | sobel | canny] in 2×2 grid
  Print description of each filter
END
```

## Code

```python
import cv2
import numpy as np
import matplotlib.pyplot as plt
from google.colab import files

uploaded = files.upload()
path = list(uploaded.keys())[0]

img = cv2.imread(path)
img_rgb = cv2.cvtColor(img, cv2.COLOR_BGR2RGB)
gray = cv2.cvtColor(img, cv2.COLOR_BGR2GRAY)

gaussian = cv2.GaussianBlur(gray, (25,25), 0)

sobelx = cv2.Sobel(gray, cv2.CV_64F, 1, 0, ksize=5)
sobely = cv2.Sobel(gray, cv2.CV_64F, 0, 1, ksize=5)
sobel = cv2.magnitude(sobelx, sobely)

canny = cv2.Canny(gray, 100, 200)

plt.figure(figsize=(12,8))

plt.subplot(2,2,1)
plt.imshow(img_rgb)
plt.title("Original Image")
plt.axis('off')

plt.subplot(2,2,2)
plt.imshow(gaussian, cmap='gray')
plt.title("Gaussian Filter (Blurred)")
plt.axis('off')

plt.subplot(2,2,3)
plt.imshow(sobel, cmap='gray')
plt.title("Sobel Edge Detection")
plt.axis('off')

plt.subplot(2,2,4)
plt.imshow(canny, cmap='gray')
plt.title("Canny Edge Detection")
plt.axis('off')

plt.show()

print("Gaussian → Smooths image, reduces noise")
print("Sobel → Detects edges using gradients")
print("Canny → Detects strong and thin edges accurately")
```

## Output
- Original image
- Gaussian blurred image
- Sobel edge image
- Canny edge image
- Filter description summary

---

# 4. Morphological Operations and Otsu Thresholding

## Aim
To perform Otsu thresholding and morphological operations on a noisy image.

## Algorithm
1. Upload an image and convert it to grayscale.
2. Add salt noise (2% white pixels) at random coordinates.
3. Add pepper noise (2% black pixels) at random coordinates.
4. Apply Otsu thresholding on the noisy image using `cv2.threshold`.
5. Create a 5×5 rectangular structuring kernel using `np.ones`.
6. Apply erosion on the Otsu binary image using `cv2.erode`.
7. Apply dilation on the Otsu binary image using `cv2.dilate`.
8. Apply morphological opening using `cv2.morphologyEx`.
9. Apply morphological closing using `cv2.morphologyEx`.
10. Display all results (grayscale, noisy, Otsu, erosion, opening, closing) in a 2×3 grid.
11. Print a description of each operation.

## Pseudocode
```
START
  Upload image → convert to grayscale
  Add 2% white pixels (salt noise) at random coords
  Add 2% black pixels (pepper noise) at random coords
  Apply Otsu threshold on noisy image → binary image
  Create kernel = ones(5×5)
  Erosion = erode(otsu, kernel)
  Dilation = dilate(otsu, kernel)
  Opening = morphologyEx(otsu, MORPH_OPEN, kernel)
  Closing = morphologyEx(otsu, MORPH_CLOSE, kernel)
  Plot: [gray | noisy | otsu | erosion | opening | closing] in 2×3 grid
  Print description of each operation
END
```

## Code

```python
import cv2
import numpy as np
import matplotlib.pyplot as plt
from google.colab import files

uploaded = files.upload()
path = list(uploaded.keys())[0]

img = cv2.imread(path)
gray = cv2.cvtColor(img, cv2.COLOR_BGR2GRAY)

noise = gray.copy()
coords = [np.random.randint(0, i-1, int(0.02*gray.size)) for i in gray.shape]
noise[coords[0], coords[1]] = 255
coords = [np.random.randint(0, i-1, int(0.02*gray.size)) for i in gray.shape]
noise[coords[0], coords[1]] = 0

_, otsu = cv2.threshold(noise, 0, 255, cv2.THRESH_BINARY + cv2.THRESH_OTSU)

kernel = np.ones((5,5), np.uint8)
erosion = cv2.erode(otsu, kernel, 1)
dilation = cv2.dilate(otsu, kernel, 1)
opening = cv2.morphologyEx(otsu, cv2.MORPH_OPEN, kernel)
closing = cv2.morphologyEx(otsu, cv2.MORPH_CLOSE, kernel)

plt.figure(figsize=(10,8))

plt.subplot(2,3,1)
plt.imshow(gray, cmap='gray')
plt.title("Grayscale")
plt.axis('off')

plt.subplot(2,3,2)
plt.imshow(noise, cmap='gray')
plt.title("Noisy Image")
plt.axis('off')

plt.subplot(2,3,3)
plt.imshow(otsu, cmap='gray')
plt.title("Otsu Threshold")
plt.axis('off')

plt.subplot(2,3,4)
plt.imshow(erosion, cmap='gray')
plt.title("Erosion")
plt.axis('off')

plt.subplot(2,3,5)
plt.imshow(opening, cmap='gray')
plt.title("Opening")
plt.axis('off')

plt.subplot(2,3,6)
plt.imshow(closing, cmap='gray')
plt.title("Closing")
plt.axis('off')

plt.show()

print("Otsu → automatic thresholding")
print("Erosion → removes noise")
print("Opening → best for noise removal")
print("Closing → fills gaps")
```

## Output
- Grayscale image
- Noisy image (salt & pepper)
- Otsu binary image
- Eroded, opened, and closed images
- Operation description summary

---

# 5. Color Image Processing

## Aim
To perform pseudocolor transformation, full-color enhancement, and color-based segmentation.

## Algorithm
1. Upload an image and read it using OpenCV.
2. Convert the image to RGB format for display.
3. Convert the image to grayscale and apply `cv2.COLORMAP_JET` for pseudocolor mapping.
4. Convert the image to YCbCr and split into Y, Cr, Cb channels.
5. Apply histogram equalization on the Y (luminance) channel using `cv2.equalizeHist`.
6. Merge the equalized Y with original Cr and Cb channels.
7. Convert the merged YCbCr back to RGB to get the enhanced image.
8. Convert the image to HSV and define lower/upper bounds for red color.
9. Create a binary mask using `cv2.inRange` and apply it with `cv2.bitwise_and`.
10. Display all four results (original, pseudocolor, enhanced, segmented) in a 2×2 grid.

## Pseudocode
```
START
  Upload image → convert BGR → RGB
  Convert gray → apply COLORMAP_JET → pseudocolor
  Convert BGR → YCbCr → split Y, Cr, Cb
  Equalize Y channel → merge (Y_eq, Cr, Cb) → convert to RGB → enhanced
  Convert BGR → HSV
  Define red range: lower=[0,120,70], upper=[10,255,255]
  mask = inRange(hsv, lower, upper)
  seg = bitwise_and(img_rgb, img_rgb, mask)
  Plot: [original | pseudocolor | enhanced | segmented] in 2×2 grid
  Print description of each step
END
```

## Code

```python
import cv2
import numpy as np
import matplotlib.pyplot as plt
from google.colab import files

uploaded = files.upload()
path = list(uploaded.keys())[0]

img = cv2.imread(path)
img_rgb = cv2.cvtColor(img, cv2.COLOR_BGR2RGB)

gray = cv2.cvtColor(img, cv2.COLOR_BGR2GRAY)

pseudo = cv2.applyColorMap(gray, cv2.COLORMAP_JET)

ycrcb = cv2.cvtColor(img, cv2.COLOR_BGR2YCrCb)
y, cr, cb = cv2.split(ycrcb)
y_eq = cv2.equalizeHist(y)
enhanced = cv2.cvtColor(cv2.merge((y_eq, cr, cb)), cv2.COLOR_YCrCb2RGB)

hsv = cv2.cvtColor(img, cv2.COLOR_BGR2HSV)
lower = np.array([0,120,70])
upper = np.array([10,255,255])
mask = cv2.inRange(hsv, lower, upper)
seg = cv2.bitwise_and(img_rgb, img_rgb, mask=mask)

plt.figure(figsize=(10,8))

plt.subplot(2,2,1)
plt.imshow(img_rgb)
plt.title("Original Image")
plt.axis('off')

plt.subplot(2,2,2)
plt.imshow(cv2.cvtColor(pseudo, cv2.COLOR_BGR2RGB))
plt.title("Pseudocolor")
plt.axis('off')

plt.subplot(2,2,3)
plt.imshow(enhanced)
plt.title("Full-Color Enhancement")
plt.axis('off')

plt.subplot(2,2,4)
plt.imshow(seg)
plt.title("Color Segmentation")
plt.axis('off')

plt.show()

print("Pseudocolor → grayscale to color mapping")
print("Enhancement → improves brightness/contrast")
print("Segmentation → extracts specific color (red)")
```

## Output
- Pseudocolor image (JET colormap)
- Enhanced color image (equalized luminance)
- Binary color mask
- Segmented red-region output image

---

# 6. Corner Detection and Feature Matching Between Stereo Images

## Aim
To detect corners and match features between two stereo images.

## Algorithm
1. Upload two stereo images using `files.upload()`.
2. Read both images using `cv2.imread` from the uploaded filenames.
3. Convert both images to grayscale using `cv2.cvtColor`.
4. Create an ORB detector using `cv2.ORB_create()`.
5. Detect keypoints and compute descriptors for both grayscale images.
6. Create a Brute-Force Matcher with `cv2.NORM_HAMMING` and `crossCheck=True`.
7. Match descriptors from both images using `bf.match`.
8. Sort matches by distance (ascending) to get best matches first.
9. Draw the top 30 matches using `cv2.drawMatches`.
10. Print keypoint counts for both images and total match count.
11. Display the matched image using matplotlib.

## Pseudocode
```
START
  Upload two images → read both with cv2.imread
  Convert both → grayscale
  Create ORB detector
  Detect keypoints and descriptors for img1 and img2
  Create BFMatcher(NORM_HAMMING, crossCheck=True)
  matches = bf.match(des1, des2)
  Sort matches by distance (ascending)
  Draw top 30 matches → matched_img
  Print: keypoints in img1, img2, total matches
  Display matched_img
END
```

## Code

```python
from google.colab import files
uploaded = files.upload()

file_names = list(uploaded.keys())
img1 = cv2.imread(file_names[0])
img2 = cv2.imread(file_names[1])

gray1 = cv2.cvtColor(img1, cv2.COLOR_BGR2GRAY)
gray2 = cv2.cvtColor(img2, cv2.COLOR_BGR2GRAY)

orb = cv2.ORB_create()
kp1, des1 = orb.detectAndCompute(gray1, None)
kp2, des2 = orb.detectAndCompute(gray2, None)

bf = cv2.BFMatcher(cv2.NORM_HAMMING, crossCheck=True)
matches = bf.match(des1, des2)
matches = sorted(matches, key=lambda x: x.distance)

matched_img = cv2.drawMatches(img1, kp1, img2, kp2, matches[:30], None, flags=2)

print("Keypoints in Image 1:", len(kp1))
print("Keypoints in Image 2:", len(kp2))
print("Total Matches:", len(matches))

plt.figure(figsize=(18, 10))
plt.imshow(cv2.cvtColor(matched_img, cv2.COLOR_BGR2RGB))
plt.title("Feature Matching")
plt.axis("off")
plt.show()
```

## Output
- Keypoint count for both images
- Total number of matches
- Stereo matching visualization (top 30 matches)

---

# 7. Object Detection Using YOLOv5

## Aim
To detect objects in an image using YOLOv5.

## Algorithm
1. Install the `ultralytics` library and import YOLO.
2. Load the pretrained YOLOv5s model using `YOLO("yolov5s.pt")`.
3. Upload an image using `files.upload()` and read it with `cv2.imread`.
4. Validate that the image was loaded successfully; exit if not.
5. Display the original image using `cv2_imshow`.
6. Run object detection by passing the image to the YOLO model.
7. Check if any bounding boxes were detected; print count or "No objects detected".
8. Generate the annotated output image using `results[0].plot()`.
9. Display the detection result with bounding boxes using `cv2_imshow`.
10. Iterate through detected boxes, extract class and confidence, and print each.

## Pseudocode
```
START
  Install ultralytics → load YOLO("yolov5s.pt")
  Upload image → read with cv2.imread
  If image is None → print error and exit
  Display original image
  results = model(img)
  If no boxes detected → print "No objects detected"
  Else print count of detected objects
  output = results[0].plot() → display annotated image
  For each box in results[0].boxes:
    cls = class index; conf = confidence score
    Print model.names[cls] and confidence
END
```

## Code

```python
!pip install -q ultralytics

import cv2
from ultralytics import YOLO
from google.colab import files
from google.colab.patches import cv2_imshow

model = YOLO("yolov5s.pt")

uploaded = files.upload()
paths = list(uploaded.keys())

if len(paths) == 0:
    print("Error: No image uploaded!")
    exit()

img = cv2.imread(paths[0])

if img is None:
    print("Error: Image not loaded!")
    exit()

print("Original Image")
cv2_imshow(img)

results = model(img)

if len(results[0].boxes) == 0:
    print("No objects detected!")
else:
    print("Objects detected:", len(results[0].boxes))

output = results[0].plot()

print("Detection Result")
cv2_imshow(output)

print("\nDetected Objects:")
for box in results[0].boxes:
    cls = int(box.cls[0])
    conf = float(box.conf[0])
    print(model.names[cls], round(conf, 2))
```

## Output
- Original image
- Annotated image with bounding boxes
- Detected object names and confidence scores

---

# 8. Advanced Deep Learning Techniques

## 8.1 Object Recognition Using CNN

## Aim
To recognize objects in an image using CNN classification (MobileNetV2), object detection (YOLOv5), and semantic segmentation (DeepLabV3).

## Algorithm
1. Install required libraries: `tensorflow`, `ultralytics`, `torchvision`.
2. Upload an image and read it with `cv2.imread`; exit if loading fails.
3. Convert the image to RGB and display the original.
4. Load `MobileNetV2` pretrained on ImageNet; resize image to 224×224 and preprocess.
5. Run `model_cnn.predict` and decode top-3 predictions with labels and confidence scores.
6. Load YOLOv5s model and run detection on the original image.
7. Plot detection results using `res[0].plot()` and display with `cv2_imshow`.
8. Print each detected object name and confidence score.
9. Load `deeplabv3_resnet50` pretrained model in eval mode.
10. Apply transforms (ToPILImage → Resize 256×256 → ToTensor) and add batch dimension.
11. Run inference with `torch.no_grad`, extract `argmax` mask, and display segmentation output.

## Pseudocode
```
START
  Install tensorflow, ultralytics, torchvision
  Upload image → read with cv2.imread; if None → exit
  Convert BGR → RGB → display original
  Load MobileNetV2(imagenet) → resize to 224×224 → preprocess → predict
  Decode top-3 predictions → print label and confidence
  Load YOLO("yolov5s.pt") → run on img → plot result → display
  Print each detected object name and confidence
  Load deeplabv3_resnet50(pretrained) → set eval mode
  Transform: ToPILImage → Resize(256×256) → ToTensor → unsqueeze(0)
  Run model with no_grad → out['out'][0] → argmax(0) → byte mask
  Display segmentation mask
END
```

## Code

```python
!pip install -q tensorflow ultralytics torchvision

import cv2, torch
import numpy as np
from google.colab import files
from google.colab.patches import cv2_imshow
from ultralytics import YOLO
import tensorflow as tf
import torchvision.transforms as T
from torchvision.models.segmentation import deeplabv3_resnet50

uploaded = files.upload()
path = list(uploaded.keys())[0]

img = cv2.imread(path)

if img is None:
    print("Error loading image!")
    exit()

img_rgb = cv2.cvtColor(img, cv2.COLOR_BGR2RGB)

print("Original Image")
cv2_imshow(img)

model_cnn = tf.keras.applications.MobileNetV2(weights="imagenet")
x = cv2.resize(img_rgb, (224,224))
x = tf.keras.applications.mobilenet_v2.preprocess_input(x)
x = np.expand_dims(x, axis=0)

pred = model_cnn.predict(x)
decoded = tf.keras.applications.mobilenet_v2.decode_predictions(pred, top=3)[0]

print("\nCNN Classification:")
for _, label, conf in decoded:
    print(label, round(conf,2))

model_yolo = YOLO("yolov5s.pt")
res = model_yolo(img)
det = res[0].plot()

print("\nObject Detection")
cv2_imshow(det)

print("Detected Objects:")
for b in res[0].boxes:
    print(model_yolo.names[int(b.cls[0])], round(float(b.conf[0]),2))

model_seg = deeplabv3_resnet50(pretrained=True).eval()
transform = T.Compose([T.ToPILImage(), T.Resize((256,256)), T.ToTensor()])
inp = transform(img_rgb).unsqueeze(0)

with torch.no_grad():
    out = model_seg(inp)['out'][0]

mask = out.argmax(0).byte().cpu().numpy()

print("\nSegmentation Output")
cv2_imshow(mask)
```

## Output
- Original image
- Top-3 CNN classification labels with confidence scores
- YOLOv5 annotated detection image with object names and confidence
- DeepLabV3 semantic segmentation mask

---

# Conclusion

This set of practicals covers:

- Image acquisition and sampling
- Color space conversion
- Filtering and edge detection
- Morphological operations and thresholding
- Color image processing
- Corner detection and stereo matching
- Object detection using YOLOv5
- CNN recognition and segmentation

All experiments are written in a simple way so that they can be directly used in Google Colab.