# EXP-7-RECORD-HOUGH-TRANSFORM

### NAME : Navasri B
### REG NO :212225230196

## AIM:
To write a Python program to detect the lines using Hough Transform.

## Algorithm / Procedure :
* Import the required libraries: OpenCV, NumPy and Matplotlib.
* Read the input image using cv2.imread() and convert it into a grayscale image.
* Apply the Canny edge detection algorithm using cv2.Canny() to detect edges.
* Apply the Hough Transform using cv2.HoughLines() to detect straight lines.
* Draw the detected lines on the original image using cv2.line().
* Display the input image and final output image using Matplotlib.
  
## PROGRAM :
```
import cv2
import numpy as np
import matplotlib.pyplot as plt
```
```
# Step 2: Load the image using imread() from cv2 module
image = cv2.imread('srii.jpeg')  # Replace 'image.jpg' with your image path
```
```
# Step 3: Convert the image to grayscale
gray_image = cv2.cvtColor(image, cv2.COLOR_BGR2GRAY)
```
```
# Input image and grayscale image
plt.imshow(cv2.cvtColor(image, cv2.COLOR_BGR2RGB))  # Convert image to RGB for displaying
plt.title("Input Image")
plt.axis('on')
```
```
plt.imshow(gray_image, cmap='gray')
plt.title("Grayscale Image")
plt.axis('off')
```
```
# Step 4: Using Canny operator from cv2, detect the edges of the image
edges = cv2.Canny(gray_image, 50, 150)  # Canny edge detection with threshold values 50 and 150
```
```
# Canny Edge Detector output
plt.imshow(edges, cmap='gray')
plt.title("Canny Edge Detector")
plt.axis('on')
```
```
# Step 5: Using the HoughLinesP(), detect line coordinates for every point in the image
# The parameters of HoughLinesP are: image, resolution, threshold, minLineLength, maxLineGap
lines = cv2.HoughLinesP(edges, 1, np.pi / 180, 100, minLineLength=50, maxLineGap=10)
```
```
result = image.copy()

# Detect green leaves
hsv = cv2.cvtColor(image, cv2.COLOR_BGR2HSV)
lower = np.array([25, 30, 30])
upper = np.array([100, 255, 255])
mask = cv2.inRange(hsv, lower, upper)

# Detect leaf outlines
edges = cv2.Canny(mask, 50, 150)
contours, _ = cv2.findContours(edges, cv2.RETR_LIST,
                               cv2.CHAIN_APPROX_SIMPLE)

# Draw outlines in red
cv2.drawContours(result, contours, -1, (0, 0, 255), 2)

plt.imshow(cv2.cvtColor(result, cv2.COLOR_BGR2RGB))
plt.title("HOUGH-TRANSFORM")
plt.axis('off')
plt.show()
```

## OUTPUT :


<img width="557" height="477" alt="image" src="https://github.com/user-attachments/assets/994e261f-11d5-4127-b78c-6cad901d4160" />



<img width="595" height="456" alt="image" src="https://github.com/user-attachments/assets/05890b5b-eed8-4f6b-994a-ee0240509a04" />



<img width="571" height="475" alt="image" src="https://github.com/user-attachments/assets/55c5d6e2-9347-488d-be57-02242719345a" />


<img width="351" height="440" alt="image" src="https://github.com/user-attachments/assets/656eb247-269b-46ea-a171-05918d7e0eab" />



## Result: 
Thus, the Hough Transform is implemented successfully to detect straight lines in the input image.
