# Comparison on MNIST Dataset , with applying PCA and without PCA

Comparison of K-Nearest Neighbors (KNN) classifier performance on the MNIST dataset before and after applying Principal Component Analysis (PCA).

| Metric | without_PCA | with_PCA |
| :--- | :--- | :--- |
| Prediction Time | 125.79 s | 9.41 s |
| Accuracy Score | 0.9819 (98.19%) | 0.9693 (96.93%) |

* **Speed:** Applying PCA reduced prediction time by ~92.5% (about 13.4x faster).
* **Accuracy:** Accuracy dropped slightly by 1.26% after dimensionality reduction.