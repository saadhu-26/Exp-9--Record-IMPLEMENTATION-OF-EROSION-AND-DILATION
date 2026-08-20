# Exp-9--Record-IMPLEMENTATION-OF-EROSION-AND-DILATION
## Aim
To write a Python program using OpenCV to perform morphological operations such as Erosion and Dilation on an image.

The program performs the following operations:

- Image Erosion
- Image Dilation
- 
## Software Used
- Anaconda – Python 3.7
- Jupyter Notebook / VS Code
- OpenCV (cv2)
- NumPy
- Matplotlib
  
## Algorithm
### Step 1:
Import the required libraries: OpenCV, NumPy, and Matplotlib.

### Step 2:
Create a blank image using NumPy.

### Step 3:
Insert text onto the image using OpenCV's text drawing function.

### Step 4:
Display the original image.

### Step 5:
Create a structuring element (kernel) of suitable size.

### Step 6: Image Erosion
- Apply the erosion operation using the created kernel.
- Remove pixels from the boundaries of foreground objects.
- Display the eroded image.

### Step 7: Image Dilation
- Apply the dilation operation using the same kernel.
- Add pixels to the boundaries of foreground objects.
- Display the dilated image.

### Step 8:
Compare the original, eroded, and dilated images.

## Developed By

- ### Name: SAADHANA A

- ### Register No: 212225240126

## Program
```
import cv2
import numpy as np
import matplotlib.pyplot as plt
image = np.zeros((500, 500, 3), dtype=np.uint8)
font = cv2.FONT_HERSHEY_SIMPLEX
cv2.putText(image, 'Have a Nice Day!', (100, 250), font, 1, (255, 255, 255), 2, cv2.LINE_AA)
plt.imshow(cv2.cvtColor(image, cv2.COLOR_BGR2RGB))  
plt.title("Input Image with Text")
plt.axis('off')
```
```
kernel = np.ones((3, 3), np.uint8)
eroded_image = cv2.erode(image, kernel, iterations=1)
plt.imshow(cv2.cvtColor(eroded_image, cv2.COLOR_BGR2RGB))  
plt.title("Eroded Image")
plt.axis('off')
```
```
dilated_image = cv2.dilate(image, kernel, iterations=1)
plt.imshow(cv2.cvtColor(dilated_image, cv2.COLOR_BGR2RGB)) 
plt.title("Dilated Image")
plt.axis('off')
```

## Output

### Original Image
- A text image containing characters is displayed.
- The image serves as the input for morphological processing.


<img width="446" height="362" alt="Screenshot 2026-08-20 215414" src="https://github.com/user-attachments/assets/21ef7fdb-f17e-4110-b59f-14bc71fc4efe" />


### Erosion
- Original image is displayed.
- Eroded image is displayed.
- The thickness of the characters is reduced.
- Object boundaries shrink inward.


<img width="463" height="357" alt="Screenshot 2026-08-20 215431" src="https://github.com/user-attachments/assets/6b518339-2e28-453a-9d8a-92f165d514cb" />


### Dilation
- Original image is displayed.
- Dilated image is displayed.
- The thickness of the characters increases.
- Object boundaries expand outward.


<img width="448" height="356" alt="Screenshot 2026-08-20 215445" src="https://github.com/user-attachments/assets/c77ebe62-5c86-4a05-8ffd-6b13fdcd16f3" />


## Result
Thus, the morphological operations Erosion and Dilation are successfully implemented using OpenCV.
