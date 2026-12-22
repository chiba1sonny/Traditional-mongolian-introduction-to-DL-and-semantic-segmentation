# Which pixels belong to the road marking?

Imagine a tiny image of a white stripe on asphalt. A classifier can tell us that a stripe is present. A segmentation model must also tell us where it is.

Each cell below represents one pixel. **1** means paint and **0** means asphalt.

| Row | Ground truth | Prediction |
| --- | --- | --- |
| Top | 0 1 0 0 | 0 1 0 0 |
| Middle | 0 1 0 0 | 0 1 1 0 |
| Bottom | 0 1 0 0 | 0 0 0 0 |

1. Circle each missed paint pixel and each extra paint pixel.
2. Count matching labels across all twelve positions.
3. For the paint class, divide the number of pixels marked as paint in both masks by the number marked as paint in either mask.
4. Repeat with a model that predicts asphalt everywhere.

<details>
<summary>Check your reasoning</summary>

Two paint pixels are correct. The middle row has one false positive, and the bottom row has one false negative. Accuracy is 10/12 (83.3%). Paint intersection over union is 2/4 (50%).

Predicting asphalt everywhere gives 9/12 (75%) accuracy and 0/3 (0%) paint IoU. Overall accuracy can obscure how poorly a small class is detected.
</details>

[Return to the slides](README.md)
