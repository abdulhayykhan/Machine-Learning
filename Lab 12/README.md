# Lab # 12: ML x AR, Real-Time Object Classification Overlay

- **Course**: Machine Learning (Practical) [AI-3202]
- **Name**: [Abdul Hayy Khan](https://abdulhayykhan.dev)
- **Roll No**: 24F-AI-051
- **Instructor**: Engr. Hamza Farooqui
- **Department**: Artificial Intelligence, Dawood University of Engineering and Technology, Karachi

## Objective

To build a real-time object classification overlay for augmented reality, where a pretrained detection model identifies objects in the camera view and floating labels with bounding boxes are drawn over them, and to reflect on inference latency in an AR setting.

## Abstract

Augmented reality applications combine the real world with digital information, and machine learning allows an AR system to understand what it is looking at. In this lab, an AR object classification overlay was simulated in Python, because Unity, AR Foundation, and a Meta Quest headset were not available locally. A pretrained YOLOv8n object detection model, exported to ONNX and run on CPU through ONNX Runtime, was applied to a sample indoor scene image. The model detected three objects with high confidence, a cup at 0.940, a laptop at 0.903, and a person at 0.898, and the detections were drawn as an AR style overlay with bounding boxes, floating labels, and a heads-up panel reporting the object count and inference latency. The measured average inference latency on the laptop CPU was 522.4 ms per image, about 1.9 frames per second, which shows why latency optimization is essential before such a pipeline can run smoothly in a live AR headset.

## Theoretical Background

### 1. Augmented Reality and Machine Learning

Augmented reality overlays digital content on the real world through a headset or phone camera. For the overlay to be meaningful, the system must understand the scene. Object detection provides this understanding by locating objects in the camera frame and labeling them, so that information can be attached to real objects in view. This is used in applications such as AR navigation, warehouse assistance, education, and maintenance support.

### 2. Object Detection

Object detection goes beyond image classification. Instead of giving one label for the whole image, it predicts a bounding box and a class label for every object in the image, along with a confidence score. Modern detectors such as YOLO, which stands for You Only Look Once, predict all boxes and classes in a single forward pass of the network, which makes them fast enough for real-time use.

### 3. YOLOv8 and Pretrained Models

YOLOv8 is a family of object detection models. The nano variant, YOLOv8n, is the smallest and fastest, designed for edge devices and real-time applications. In this lab, a YOLOv8n model pretrained on the COCO dataset was used, which means it can already recognize 80 everyday object classes such as person, laptop, cup, chair, and cell phone without any additional training. Using a pretrained model is the standard approach in AR prototypes, because training a detector from scratch needs a large labeled dataset and significant compute.

### 4. Preprocessing and Postprocessing

The model expects a fixed size input, 640 x 640 in this lab. The scene image was resized with letterbox padding, which preserves the aspect ratio by adding padding instead of stretching the image, then converted into a normalized tensor. The raw model output contains thousands of candidate boxes, 8,400 anchors in this case. Candidates below a confidence threshold of 0.40 were discarded, and non-maximum suppression, or NMS, removed duplicate overlapping boxes for the same object, keeping only the most confident one. Out of 31 candidate detections above the threshold, NMS kept the final 3.

### 5. Latency in AR

Latency is the delay between capturing a camera frame and showing the result. In AR, the label must stay attached to the object while the head or camera moves. If inference is slow, the bounding box lags behind the object and the overlay feels unstable, which can also cause discomfort for the user. Practical ways to reduce latency include using a smaller input size, quantizing the model to INT8, and running inference on a GPU or a neural processing unit instead of a CPU.

## Model and Sample Scene

| Item | Detail |
| --- | --- |
| Model | YOLOv8n, pretrained on COCO, exported to ONNX |
| Classes | 80 COCO object classes |
| Runtime | ONNX Runtime, CPU execution provider |
| Model input | 640 x 640 letterboxed image tensor |
| Confidence threshold | 0.40 |
| NMS IoU threshold | 0.45 |
| Sample scene | Indoor desk scene, 1280 x 853, Pexels photo 7793131 |

The sample scene shows a person at a desk with a laptop and a cup, which represents the kind of indoor environment where an AR overlay would label everyday objects.

## Lab Tasks

### Task 1: Import Libraries

1. Imported OpenCV, NumPy, Pandas, Matplotlib, and ONNX Runtime.

### Task 2: Download the Sample Scene and Pretrained Model

1. Downloaded the sample scene image and the YOLOv8n ONNX model into a local assets folder, cached for reuse.

### Task 3: Load and Display the Sample Scene

1. Loaded the 1280 x 853 scene image and displayed it.

### Task 4: Preprocess the Image for the Model

1. Resized the image to 640 x 640 using letterbox padding to preserve the aspect ratio.
2. Converted it into a normalized input tensor of shape (1, 3, 640, 640).

### Task 5: Load the Model and Measure Latency

1. Loaded the ONNX model on CPU.
2. Measured average inference latency over 10 runs after a warmup run.

### Task 6: Decode Detections and Apply NMS

1. Decoded bounding boxes, class ids, and confidences from the raw output.
2. Filtered candidates using a 0.40 confidence threshold and removed duplicates using non-maximum suppression.
3. Built a detections table with labels, confidences, and box coordinates mapped back to the original image.

### Task 7: Draw the AR Style Overlay

1. Drew bounding boxes and floating labels with confidence scores over each detected object.
2. Added a heads-up panel reporting the detected object count and inference latency.
3. Saved and displayed the final output picture.

## Results

![AR overlay output](lab12_output.png)

Detections after non-maximum suppression:

| Label | Confidence | x_min | y_min | x_max | y_max |
| --- | ---: | ---: | ---: | ---: | ---: |
| cup | 0.940 | 700 | 650 | 834 | 832 |
| laptop | 0.903 | 1 | 467 | 648 | 840 |
| person | 0.898 | 364 | 50 | 821 | 730 |

| Measure | Value |
| --- | ---: |
| Candidate detections above threshold | 31 |
| Detections after NMS | 3 |
| Average inference latency (laptop CPU) | 522.4 ms per image |
| Approximate frame rate | 1.9 FPS |

The model detected the main objects in the scene, person, laptop, and cup, each with high confidence, so the floating labels in the overlay are easy to trust in this sample. The chair and the monitor on the left were not reported at the 0.40 confidence threshold, which shows the accuracy tradeoff of a small model. Raising the threshold removes weak and false detections, but it can also hide real objects that are partly occluded or at the edge of the frame.

The measured latency of 522.4 ms per image on a laptop CPU is far from the smooth frame rate an AR headset needs. A live AR feed also needs camera capture, tracking, and rendering time on top of inference. If the total delay grows, the box lags behind the object and the overlay feels unstable. A smaller input size, INT8 quantization, or GPU acceleration would be needed for a real deployment.

## Conclusion

In this lab, a pretrained YOLOv8n model was run on a sample indoor scene to simulate the AR object classification overlay. The output picture shows bounding boxes with label and confidence for each detected object, along with a heads-up panel reporting the object count and inference latency. The same pipeline, camera frame in, detections out, labels drawn in view, is what would run inside the Unity and AR Foundation version on a headset. The lab shows both the strength of pretrained detectors, which labeled the scene accurately with no training, and the main practical challenge of ML in AR, which is keeping inference latency low enough for the overlay to feel stable.

## Lab Outcomes

- Understood how object detection supports augmented reality overlays.
- Used a pretrained YOLOv8n model through ONNX Runtime for inference on CPU.
- Applied letterbox preprocessing, confidence thresholding, and non-maximum suppression.
- Drew an AR style overlay with bounding boxes, floating labels, and a heads-up panel.
- Measured inference latency and reflected on its importance in real-time AR.

## Files

- [lab12.ipynb](lab12.ipynb)
- [Lab12.pdf](Lab12.pdf)
- [lab12_output.png](lab12_output.png)

## Technologies

Python, OpenCV, NumPy, Pandas, Matplotlib, ONNX Runtime, Jupyter Notebook.
