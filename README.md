# EXP-NO-9-Record-IMPLEMENTATION-OF-EROSION-AND-DILATION
## NAME : D.janani
## REG NO : 212225040142

## Aim

To write a Python program using OpenCV to perform morphological operations such as Erosion and Dilation on an image.

The program performs the following operations:

- Image Erosion
- Image Dilation

## Software Used

- Anaconda – Python 3.7
- Jupyter Notebook / VS Code
- OpenCV (cv2)
- NumPy
- Matplotlib

## Algorithm:

1. Import the required libraries such as OpenCV, NumPy and Matplotlib.

2. Create a black image and add text to it using the `cv2.putText()` function.

3. Define a kernel matrix using NumPy.

4. Apply the **Erosion** operation to the input image using `cv2.erode()` to reduce the size of the foreground objects.

5. Apply the **Dilation** operation using `cv2.dilate()` to increase the size of the foreground objects.

6. Display the original input image.

7. Display the eroded image.

8. Display the dilated image using Matplotlib.

9. Observe and compare the results of erosion and dilation.

# PROGRAM:

import cv2
import numpy as np
import matplotlib.pyplot as plt

# Create a blank image
image = np.zeros((500, 700, 3), dtype=np.uint8)

# Add text on the image using cv2.putText
font = cv2.FONT_HERSHEY_SIMPLEX
cv2.putText(image, ' Janani ', (100, 250), font, 1, (300, 300, 255), 2, cv2.LINE_AA)

array([[[0, 0, 0],
        [0, 0, 0],
        [0, 0, 0],
        ...,
        [0, 0, 0],
        [0, 0, 0],
        [0, 0, 0]],

       [[0, 0, 0],
        [0, 0, 0],
        [0, 0, 0],
        ...,
        [0, 0, 0],
        [0, 0, 0],
        [0, 0, 0]],

       [[0, 0, 0],
        [0, 0, 0],
        [0, 0, 0],
        ...,
        [0, 0, 0],
        [0, 0, 0],
        [0, 0, 0]],

       ...,

       [[0, 0, 0],
        [0, 0, 0],
        [0, 0, 0],
        ...,
        [0, 0, 0],
        [0, 0, 0],
        [0, 0, 0]],

       [[0, 0, 0],
        [0, 0, 0],
        [0, 0, 0],
        ...,
        [0, 0, 0],
        [0, 0, 0],
        [0, 0, 0]],

       [[0, 0, 0],
        [0, 0, 0],
        [0, 0, 0],
        ...,
        [0, 0, 0],
        [0, 0, 0],
        [0, 0, 0]]], shape=(500, 700, 3), dtype=uint8)

        # Display the input image
plt.imshow(cv2.cvtColor(image, cv2.COLOR_BGR2RGB))  # Convert BGR to RGB for displaying
plt.title("Input Image with Text")
plt.axis('off')


# Create a simple square kernel (3x3)
kernel = np.ones((3, 3), np.uint8)

# Apply erosion (shrinking effect)
eroded_image = cv2.erode(image, kernel, iterations=1)

# Display the eroded image
plt.imshow(cv2.cvtColor(eroded_image, cv2.COLOR_BGR2RGB))  # Convert BGR to RGB
plt.title("Eroded Image")
plt.axis('off')

# Apply dilation (expanding effect)
dilated_image = cv2.dilate(image, kernel, iterations=1)

# Display the dilated image
plt.imshow(cv2.cvtColor(dilated_image, cv2.COLOR_BGR2RGB))  # Convert BGR to RGB
plt.title("Dilated Image")
plt.axis('off')


## OUTPUT:

## INPUT IMAGE WITH TEXT:
<img width="608" height="440" alt="image" src="https://github.com/user-attachments/assets/7d11adae-02d7-4683-93b2-1f582fa8b043" />


## ERODED IMAGE:
<img width="620" height="483" alt="image" src="https://github.com/user-attachments/assets/a808bfb1-9567-4a2b-9078-e1dfc5ccf084" />


## DILATED IMAGE:
<img width="632" height="462" alt="image" src="https://github.com/user-attachments/assets/33e9d798-7b98-4014-bab2-4fe5ec322352" />

## RESULT :

Thus, the morphological operations **Erosion** and **Dilation** are successfully implemented using OpenCV.





