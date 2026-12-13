# Lab # 13: ML x AR, Gesture Recognition

- **Course**: Machine Learning (Practical) [AI-3202]
- **Name**: [Abdul Hayy Khan](https://abdulhayykhan.dev)
- **Roll No**: 24F-AI-051
- **Instructor**: Engr. Hamza Farooqui
- **Department**: Artificial Intelligence, Dawood University of Engineering and Technology, Karachi

## Objective

To recognize hand gestures from hand landmark data using a machine learning classifier, and to map each recognized gesture to an augmented reality menu action.

## Abstract

Hand gesture recognition allows users to interact with augmented reality systems naturally, without controllers, by simply moving their hands. In this lab, gesture recognition was implemented in Python using a hand gesture landmark dataset, because Unity, AR Foundation, and a Meta Quest headset were not available locally. Three gestures were selected from the dataset, Open, Close, and Ok, with 9,023 samples in total. Each sample contains 21 hand landmarks, which were normalized relative to the wrist and hand scale so the classifier learns the shape of the gesture instead of its position. A Random Forest classifier with 200 trees achieved 99.94 percent test accuracy, with only 1 wrong prediction out of 1,805 test samples, while a KNN baseline reached 100.0 percent. Each gesture was mapped to an AR action: Open shows the menu, Close closes the menu, and Ok selects or confirms. The final output picture shows a test hand skeleton with the predicted gesture, its confidence, and the AR action it triggers.

## Theoretical Background

### 1. Gesture Recognition in AR

In augmented reality, hand tracking lets the user interact with virtual objects using natural hand movements. A headset camera observes the hand, a tracking model estimates the positions of hand joints, and a classifier decides which gesture the user is making. The recognized gesture then triggers an action, such as opening a menu, selecting an item, or confirming a choice. This removes the need for physical controllers and makes interaction feel natural.

### 2. Hand Landmarks

Instead of working with raw camera images, modern hand tracking models represent the hand as 21 landmarks, which are key points on the wrist, palm, and each finger joint. Each landmark has x and y coordinates, so one hand sample becomes 42 numbers. Landmarks are a compact and robust representation, because the classifier only needs the geometry of the hand, not the background, lighting, or skin tone of the image.

### 3. Landmark Normalization

The same gesture can appear anywhere in the camera frame and at different sizes depending on the distance from the camera. To remove this variation, the landmarks in this lab were made relative to the wrist by subtracting the wrist position, then divided by the largest coordinate value in the sample. After normalization, the wrist sits at the origin and the hand has a consistent scale, so the classifier learns the shape of the gesture itself.

### 4. Gesture Classification

Once landmarks are normalized, gesture recognition becomes a standard classification problem. In this lab, a Random Forest classifier was used. Its many decision trees vote on the gesture, and each tree checks landmark positions, for example whether the fingertips are far from the wrist, which happens in an open hand, or folded close to the palm, which happens in a closed fist. The Ok gesture has its own shape, with the thumb and index finger forming a circle while the other fingers stay extended. A K-Nearest Neighbors classifier was also trained as a simple baseline for comparison.

### 5. AR Action Mapping

A recognized gesture is only useful when it is connected to an action in the AR interface. In this lab, the three gestures were mapped to a simple menu interaction:

| Gesture | AR Action |
| --- | --- |
| Open | Menu appears |
| Close | Menu closes |
| Ok | Select / confirm |

This kind of mapping is the core of gesture based AR interfaces, where a small set of clear, distinct gestures controls the whole interaction.

## Dataset

The Hand Gesture Recognition Dataset: Static and Dynamic Landmarks, Zenodo record 20032888, was used in this lab. The static gestures part contains 15,029 samples across five gestures, each sample holding a label code and 42 landmark features. The label mapping was verified from the dataset label file: 0 Open, 1 Close, 2 Pointer, 3 Ok, and 4 Nice.

Three gestures were selected for the AR menu:

| Gesture | Label Code | Samples | AR Action |
| --- | ---: | ---: | --- |
| Open | 0 | 3,000 | Menu appears |
| Close | 1 | 3,026 | Menu closes |
| Ok | 3 | 2,997 | Select / confirm |

The selected dataset had 9,023 samples, 42 features, and no missing values. It was split into 7,218 training samples and 1,805 testing samples using a stratified 80/20 split.

## Lab Tasks

### Task 1: Import Libraries

1. Imported NumPy, Pandas, Matplotlib, and the scikit-learn classifiers and metrics.

### Task 2: Download the Hand Gesture Dataset

1. Downloaded and extracted the dataset from Zenodo into a local assets folder, cached for reuse.

### Task 3: Load Static Gestures and Check the Label Mapping

1. Loaded the label mapping file and verified the gesture name for each label code.
2. Loaded the 15,029 static gesture samples and counted samples per gesture.

### Task 4: Select Three Gestures and Map Them to AR Actions

1. Selected the Open, Close, and Ok gestures, giving 9,023 samples.
2. Mapped each gesture to an AR menu action.

### Task 5: Normalize the Hand Landmarks

1. Made the 21 landmarks relative to the wrist and divided by the hand scale.
2. Verified the feature matrix shape, wrist position, value range, and missing values.

### Task 6: Split the Data

1. Split the data into training and testing sets using a stratified 80/20 split.

### Task 7: Train the Gesture Classifier

1. Trained a Random Forest classifier with 200 trees.
2. Trained a KNN classifier with K = 5 as a simple baseline for comparison.

### Task 8: Evaluate the Model

1. Generated a classification report for the Random Forest model.
2. Plotted the confusion matrix.

### Task 9: Plot Hand Landmark Skeletons

1. Defined the 21 skeleton connections between the hand landmarks.
2. Plotted a representative hand skeleton for each of the three gestures.

### Task 10: AR Overlay Output Picture

1. Selected an Ok gesture from the test set and predicted it with the trained model.
2. Drew the AR overlay output picture showing the hand skeleton, predicted gesture, confidence, and AR action, and saved it.

## Results

![AR gesture output](lab13_output.png)

| Model | Test Accuracy |
| --- | ---: |
| Random Forest (200 trees) | 99.94% |
| KNN (K = 5) | 100.00% |

Random Forest confusion matrix on the 1,805 test samples:

```text
              Predicted
              Open   Close   Ok
Actual Open    600       0    0
Actual Close     0     605    0
Actual Ok        1       0  599
```

Out of 1,805 test samples, only 1 was misclassified, an Ok gesture predicted as Open. Open and Close were recognized perfectly. The final output picture shows a test Ok gesture predicted with 100.0 percent confidence, triggering the AR action "Select / confirm".

The test accuracy is very high because the landmarks are already extracted and normalized in the dataset, and the three gesture shapes are quite different from each other. One caution is that samples recorded as consecutive frames can be very similar, so a random train and test split can make the score look better than it would be on a completely new user or a live camera feed. In a real AR system, landmark extraction from the camera, changing lighting, hand occlusion, and different users would all make the task harder.

## Conclusion

In this lab, three hand gestures, Open, Close, and Ok, were recognized from normalized hand landmark data using a Random Forest classifier, achieving 99.94 percent test accuracy with only one misclassification out of 1,805 samples. Each gesture was mapped to an AR action, menu appears, menu closes, and select or confirm, and the final output picture shows a test hand skeleton with the predicted gesture, its confidence, and the AR action it triggers. The lab shows the complete pipeline behind gesture based AR interaction, from hand landmarks and normalization to classification and action mapping, and highlights that clean landmark features make the classification step itself highly accurate.

## Lab Outcomes

- Understood how hand gesture recognition enables controller free interaction in AR.
- Learned the 21 hand landmark representation and landmark normalization.
- Trained and compared Random Forest and KNN gesture classifiers.
- Evaluated the model using accuracy, a classification report, and a confusion matrix.
- Mapped recognized gestures to AR menu actions and produced an AR overlay output picture.

## Files

- [lab13.ipynb](lab13.ipynb)
- [Lab13.pdf](Lab13.pdf)
- [lab13_output.png](lab13_output.png)

## Technologies

Python, NumPy, Pandas, Matplotlib, Scikit-learn, Jupyter Notebook.
