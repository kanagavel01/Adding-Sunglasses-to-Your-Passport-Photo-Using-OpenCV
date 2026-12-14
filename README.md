# Workshop - 1: Adding Sunglasses to Your Passport Photo Using OpenCV


## Aim

To overlay a transparent PNG image (sunglasses) onto the eye region of a passport photograph using OpenCV by separating the BGR and Alpha channels and performing arithmetic masking.

## Equipment Required

• Hardware: Personal Computer / Laptop with minimum 4 GB RAM.
• Software: Python 3, Jupyter Notebook / JupyterLab.
• Libraries: OpenCV (cv2), NumPy (numpy), Matplotlib (matplotlib).
• Input Files: Portrait image (me.JPG) and transparent PNG overlay (sunglass.png).

## Procedure

1. Import Libraries: Import cv2, numpy, and matplotlib.pyplot.
2. Load Images: Read the base face image (me.JPG) and load the sunglasses image (sunglass.png) using the -1 (cv2.IMREAD_UNCHANGED) flag to retain its alpha transparency channel.
3. Resize Overlay: Resize the sunglasses image to (380, 120) so its dimensions match the eye region of the 1088 x 844 face image.
4. Separate Channels: Split the 4-channel BGRA sunglasses image into a 3-channel color image (glassBGR) and a single-channel alpha mask (glassMask1).
5. Create 3-Channel Normalized Mask: Merge glassMask1 into three channels (glassMask) and normalize pixel values from [0, 255] to [0, 1].
6. Extract Eye ROI & Apply Masking:
	• Extract the eye Region of Interest (eyeROI) from the copy of the face image at coordinates [380:500, 250:630].
	• Multiply eyeROI with (1 - glassMask) to remove pixels where the sunglasses will sit.
	• Multiply glassBGR with glassMask to isolate the sunglasses foreground.
7. Combine & Display Output: Add the masked eye region and masked sunglasses using cv2.add(), place the result back into the face image, and display the final comparison using Matplotlib.

## Program
```
python
import cv2
import numpy as np
import matplotlib.pyplot as plt

1. Load the Face Image
faceImage = cv2.imread('me.JPG')

 2. Load the Sunglass image with Alpha channel
glassPNG = cv2.imread('sunglass.png', -1)

 3. Resize the image to fit over the eye region
glassPNG = cv2.resize(glassPNG, (380, 120))

 4. Separate the Color and Alpha channels
glassBGR = glassPNG[:, :, 0:3]
glassMask1 = glassPNG[:, :, 3]

 5. Make the dimensions of the mask same as the input image (3-channel) and normalize to [0, 1]
glassMask = cv2.merge((glassMask1, glassMask1, glassMask1))
glassMask = np.uint8(glassMask / 255)

 6. Make a copy and extract the eye ROI
faceWithGlassesArithmetic = faceImage.copy()
eyeROI = faceWithGlassesArithmetic[380:500, 250:630]

 7. Create masked eye region and masked sunglass region
maskedEye = cv2.multiply(eyeROI, (1 - glassMask))
maskedGlass = cv2.multiply(glassBGR, glassMask)

 8. Combine the Sunglass in the Eye Region
eyeRoiFinal = cv2.add(maskedEye, maskedGlass)

 9. Replace the eye ROI with the augmented output
faceWithGlassesArithmetic[380:500, 250:630] = eyeRoiFinal

10. Display the Original and Final Result
plt.figure(figsize=[15, 8])
plt.subplot(121); plt.imshow(faceImage[:, :, ::-1]); plt.title("Original Image")
plt.subplot(122); plt.imshow(faceWithGlassesArithmetic[:, :, ::-1]); plt.title("With Sunglasses")
plt.show()
```

## Output

<img width="492" height="570" alt="image" src="https://github.com/user-attachments/assets/dbb93bdc-fd7d-469b-8560-210bb65f8252" />

<img width="712" height="375" alt="image" src="https://github.com/user-attachments/assets/21028468-c097-4c41-8e9f-ba7121abb7a1" />

<img width="1422" height="270" alt="image" src="https://github.com/user-attachments/assets/6894d2c4-d137-4f27-957a-ccda983bbc11" />

<img width="446" height="540" alt="image" src="https://github.com/user-attachments/assets/a630f76e-6e71-4e06-9a7c-798c5fce0262" />

<img width="1372" height="212" alt="image" src="https://github.com/user-attachments/assets/d7661cab-b66b-4972-b78f-81829502c1c5" />

<img width="1395" height="770" alt="image" src="https://github.com/user-attachments/assets/4596cfc6-e4f2-4626-876b-d71c64d88e1d" />


## Result

Thus, the transparent sunglasses PNG image was successfully separated into color and alpha channels, masked using arithmetic operations, and seamlessly overlaid onto the eye region of the passport photograph using OpenCV.
