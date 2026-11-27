# IndiSignLang -- Indian Sign Language Recognition

A deep-learning project that classifies Indian Sign Language (ISL)
hand-sign images into their corresponding sign labels. The project
covers image preprocessing, model training, evaluation, error analysis,
and prediction on new images.

## Project Overview

**Business problem:** Communication accessibility remains a challenge
for many deaf and hard-of-hearing people. This project explores image
classification as an approach to recognizing ISL hand signs.

**Project goals** 1. Inspect and preprocess sign-language images. 2.
Train models to classify the signs. 3. Evaluate model performance and
analyze incorrect predictions. 4. Save the trained model and predict
signs from new images.

> **Scope:** This notebook performs static image classification. It does
> not yet provide continuous video-based sign-language translation,
> sentence recognition, or a complete real-time communication system.

**Execution:** Run cells from top to bottom in `Google colab` by changing run time as GPU. The dataset is downloaded from the project URL by default. If it is already extracted, set `DATASET_DIR` manually in the configuration cell.

## Project Results

The notebook output shared for this run showed:

  -----------------------------------------------------------------------
  Measure                                                          Result
  ------------------------------ ----------------------------------------
  Test images evaluated                                               746

  Correct predictions                                                 741

  Incorrect predictions                                                 5

  Test accuracy                                                    99.33%

  Incorrect prediction rate                                         0.80%

  Images flagged for review at a                       Approximately 1.3%
  0.60 confidence threshold      
  -----------------------------------------------------------------------

These results describe the run represented in the notebook output.
Reproduce them by running the notebook with the same dataset, split,
preprocessing, and model checkpoint. They are not a guarantee of
performance on new people, cameras, backgrounds, or recording sessions.

## Models and Workflow

1.  **Dataset loading:** Download/extract the image dataset and identify
    class folders.
2.  **Exploratory data analysis:** Inspect class counts, image formats,
    dimensions, and sample images.
3.  **Data quality checks:** Detect unreadable images and exact
    duplicate files; review label consistency.
4.  **Data splitting:** Create training, validation, and test sets.
5.  **Preprocessing:** Resize images, convert to RGB, normalize pixel
    values, and build TensorFlow input pipelines.
6.  **Augmentation:** Apply selected transformations such as rotation,
    translation, zoom, and contrast adjustment. Horizontal flipping is
    avoided by default because mirroring can change sign meaning.
7.  **Baseline models:** Compare against a majority-class baseline and
    an HOG + SVM image-feature baseline.
8.  **Deep-learning models:** Train a custom CNN and MobileNetV2
    transfer-learning model.
9.  **Model selection and evaluation:** Compare validation results, then
    evaluate the selected model on the held-out test set.
10. **Error and confidence analysis:** Review misclassified images,
    confusion patterns, and prediction confidence.
11. **Model export and inference:** Save the model and class metadata
    and use the prediction helper for new images.

Optional computationally expensive steps, such as fine-tuning and
cross-validation, can be disabled initially to reduce CPU training time.

## Dataset

The project uses the **PRAICP-1000-IndiSignLang** image dataset.

[Download
PRAICP-1000-IndiSignLang](https://d3ilbtxij3aepc.cloudfront.net/projects/AI-Capstone-Projects/PRAICP-1000-IndiSignLang.zip)

The dataset is organized as image files grouped by sign class. The
notebook infers class labels from the relevant class-folder names.
Verify the detected dataset directory and class names before training.

## Requirements

The recorded environment used:

-   Python 3.11.18
-   TensorFlow 2.21.0
-   Windows 10

Python libraries used by the notebook include TensorFlow, NumPy, Pandas,
Matplotlib, Seaborn, scikit-learn, Pillow, scikit-image, and Joblib.


## Improvements and Further Work

-   **Check for data leakage:** If signer or recording-session
    information is available, keep each signer/session in only one data
    split. Image-level random splitting may overestimate performance if
    related images appear in multiple splits.
-   **Review the six errors:** Inspect their true and predicted labels,
    then identify recurring confusion pairs and possible image-quality
    issues.
-   **Test generalization:** Evaluate on images from new signers,
    devices, lighting conditions, distances, and backgrounds.
-   **Improve confidence handling:** Select a review threshold on
    validation data and measure how many errors it catches. Softmax
    scores are not automatically calibrated probabilities.
-   **Assess class-wise performance:** Review macro F1-score, per-class
    recall, and the confusion matrix, not accuracy alone.
-   **Extend the application:** Consider hand detection, live camera
    input, video sequence modeling, and recognition of sign sequences.
    These are future extensions, not capabilities established by the
    current static-image notebook.

## Limitations

-   The current task is classification of individual static images, not
    full ISL language understanding.
-   Performance may vary on images captured outside the dataset.
-   A high test score is meaningful only if the split is independent and
    free from duplicates or signer/session leakage.
-   Confidence scores should not be interpreted as calibrated
    probabilities without a separate calibration evaluation.
-   This project is an educational prototype and should not be treated
    as a certified accessibility or translation system.

## Suggested Repository Structure

``` text
IndiSignLang/
├── README.md
├── IndiSignLang.ipynb
├── models/
│   └── (saved model files created by the notebook)
├── outputs/
│   └── (plots, reports, and evaluation outputs)
└── dataset/
    └── (downloaded and extracted image dataset; do not necessarily commit)
```
