# Image Colour Segmentation with K-means

Uses **K-means clustering** to segment an image by colour, compressing it into K representative colours, and compares the results for different values of K.

## Approach
1. Loaded the image and reshaped it into a list of pixels (one row per pixel, one column per RGB channel).
2. Ran K-means on the pixel colours for **K = 2, 3, 5, 10, 15 and 20**.
3. Replaced each pixel with its cluster centre colour to rebuild a segmented image.
4. Plotted the six results side by side.

## Findings
- **K = 2–3:** only the most dominant colours survive, so the image is heavily simplified.
- **K = 5:** the main regions and colours become recognisable.
- **K = 10–20:** much richer detail, close to the original, but with diminishing returns and more computation.

The trade-off: higher K keeps more detail but gives less compression. In practice, K is chosen where extra clusters stop adding visible detail.

## Tech stack
Python · scikit-learn · NumPy · Pillow · Matplotlib

## How to run
Open `Task2.ipynb`, set `image_path` to your own image and run all cells.
