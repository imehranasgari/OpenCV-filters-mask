# Image Segmentation using Color Spaces (HSV & YCrCb)

This project demonstrates the implementation of image segmentation techniques based on color thresholding. It explores the practical application of different color spaces (HSV and YCrCb) to isolate specific objects and regions from images, moving from simple color filtering to a more robust, rule-based implementation of an academic paper on skin detection.

-----

## Problem Statement and Goal

In many computer vision applications, it is necessary to isolate or segment specific objects from an image. A common and effective method for this is color-based thresholding.

The goal of this project is to implement and visually validate several color segmentation methods. This includes:

1.  Isolating simple, distinct colors (like yellow).
2.  Handling more complex color ranges (like red) that wrap around the hue spectrum.
3.  Implementing robust skin detection, a common task that is often difficult to perform reliably in the standard BGR color space.

-----

## Solution Approach

This notebook explores segmentation by converting images from BGR to more suitable color spaces.

1.  **HSV (Hue, Saturation, Value) Color Space:**

      * **Simple Color Masking:** For colors like yellow, a single mask is created by defining a lower and upper bound in the HSV space and using `cv.inRange`.
      * **Complex Color Masking:** For a color like red, which wraps around the 0°/180° boundary in OpenCV's hue range, a more nuanced approach is required. Two separate masks are created (one for 0-10 and another for 160-180) and then combined to capture the complete red spectrum.

2.  **YCrCb Color Space (Skin Detection):**

      * **Simple Thresholding:** A straightforward `cv.inRange` threshold is first applied in the YCrCb space, which is known for its ability to separate luminance (Y) from chrominance (Cr, Cb), making it robust to lighting changes.
      * **Rule-Based Algorithm (from Paper):** A more advanced skin detection algorithm is implemented based on the rules defined in the academic paper **"Skin Color Model in YCbCr and YIQ Color Spaces."** This approach involves:
          * Extracting the individual Y, Cr, and Cb channels.
          * Performing complex mathematical and conditional calculations on the channel values to create rule-based masks.
          * Combining these masks using bitwise operations (`cv.bitwise_and`).
          * Refining the final mask using **morphological operations** (`cv.MORPH_OPEN`) to remove noise and **Gaussian Blurring** to smooth the results.

-----

## Technologies & Libraries

  * **Python**
  * **OpenCV (cv2):** For all core image processing, color space conversions, and masking operations.
  * **NumPy:** For numerical operations and array manipulation.
  * **Matplotlib:** For visualizing the original images, masks, and results.
  * **Jupyter Notebook:** For iterative development and demonstration.

-----

## Description about Dataset

This project does not use a formal dataset. Instead, it applies the segmentation algorithms to three individual sample images to demonstrate the various techniques:

  * `felfel-dolme.jpg`: An image of peppers, used for yellow color segmentation.
  * `gole-sorkh.jpg`: An image of a rose, used for the more complex red color segmentation.
  * `hand.jpg`: An image of a hand, used for both simple and advanced skin detection.

-----

## Installation & Execution Guide

1.  **Installation:** Ensure you have the required libraries installed:
    ```bash
    pip install opencv-python numpy matplotlib jupyter
    ```
2.  **Execution:**
      * Place the sample images (`felfel-dolme.jpg`, `gole-sorkh.jpg`, `hand.jpg`) in an `images/` directory relative to the notebook.
      * Run the cells sequentially in the `filters_photo.ipynb` notebook to see the steps and visual outputs for each segmentation method.

-----

## Sample Output

The notebook generates several visual outputs to validate each approach (outputs are embedded in the notebook):

  * **HSV Spectrum:** A visualization of the full HSV color space.
  * **Yellow Masking:** A side-by-side comparison of the original "peppers" image and the resulting binary mask highlighting the yellow regions.
  * **Red Segmentation:** A comparison of the "rose" image and the final segmented image, where only the red pixels (the flower) are retained.
  * **Skin Detection (Simple):** The original "hand" image next to the result of the simple YCrCb threshold.
  * **Skin Detection (Paper Implementation):** A three-panel plot showing the original "hand" image, the highly-refined mask generated from the paper's algorithm, and the final segmented skin.

-----

## Additional Learnings / Reflections

This project was an exploration into the practical application of different color spaces for segmentation.

  * **HSV** proved effective for simple color isolation but also highlighted the complexity of handling colors like red, which wrap around the 0/180-degree boundary. This required a two-mask approach, demonstrating a deeper understanding of the color space's properties.
  * **YCrCb** clearly demonstrated its robustness for skin detection, a task that is notoriously difficult in BGR or HSV due to variations in lighting and shade.
  * Implementing the skin detection algorithm from the **"Skin Color Model..." paper** was a valuable exercise in translating academic research into functional code. This included not only the core logic but also the practical necessity of post-processing, such as using morphological operations to clean the final mask and produce a more usable result.

-----

💡 *Some interactive outputs (e.g., plots, widgets) may not display correctly on GitHub. If so, please view this notebook via [nbviewer.org](https://nbviewer.org) for full rendering.*
![alt text](screens/35756153-a28c-4b89-bdb4-548c02049a5a.png)
![alt text](screens/d7eb0dd1-21ad-40f3-ae8d-2c4e7094bba4.png)
![alt text](screens/0c0874ab-ce57-4a62-aaba-22c46b63c604.png)
![alt text](screens/44a21d05-3fc3-4c5f-9171-3b4f07d20c73.png)
![alt text](screens/6eeb9218-4bc1-4b94-a428-25b619c5f45c.png)
![alt text](screens/03a78338-8a77-4f86-a988-0bf15aba0e84.png)
![alt text](screens/d9f2af41-a28b-4016-b690-490d2db57c4c.png)
![alt text](screens/c88b537d-1f42-40f0-88d5-674132b51242.png)
![alt text](screens/5148b654-9aa3-43ee-b185-2647a783b644.png)
![alt text](screens/703ff668-19bc-4c1f-9e7d-7db17d66a9a0.png)
-----

## 🙏 Acknowledgments

This project represents my initial steps into the practical application of computer vision. The foundational knowledge and guidance for this work were derived from the outstanding OpenCV course taught by **Alireza Akhavanpour** on the **Maktabkhooneh** platform. His ability to deconstruct complex topics into clear, actionable steps was instrumental in the successful implementation of this project.

-----
## 👤 Author

## Mehran Asgari

## **Email:** [imehranasgari@gmail.com](mailto:imehranasgari@gmail.com).

## **GitHub:** [https://github.com/imehranasgari](https://github.com/imehranasgari).

-----

## 📄 License

This project is licensed under the Apache 2.0 License – see the `LICENSE` file for details.

-----

