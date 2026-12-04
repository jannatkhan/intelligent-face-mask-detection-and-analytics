Advanced project: Intelligent Face Mask Detection & Compliance Monitoring Platform






















15














Advanced AI Engineering Portfolio Project
1. Expand the AI capabilities
Here are the features I would consider.










1. Three-class mask classification
Core feature
- Correctly worn mask
- Incorrectly worn mask
- No mask
- Confidence score and uncertainty threshold













2. Multi-face detection
- Detect 1–50 faces per frame, depending on hardware
- Individual classification
- Bounding boxes
- Face detection confidence













3. Real-time tracking
- Track detected faces across video frames
- Maintain temporary anonymous track IDs
- Avoid counting the same person repeatedly
- Track classification changes over time













4. Image quality intelligence
- Detect blurry images
- Detect poor lighting
- Detect partially hidden faces
- Reject unsuitable images













5. AI analytics dashboard
- Total faces detected
- Mask compliance percentage
- Incorrect-mask percentage
- No-mask percentage
- Daily and weekly statistics













6. Intelligent alert system
- Notify when a configured threshold is exceeded
- Display visual warnings
- Generate downloadable reports
- Configurable notification rules



2. Advanced AI features – to make it stand out
These are the features that can demonstrate deeper AI engineering knowledge.
Feature	Technology	Engineering value
Transfer learning	MobileNetV3	Efficient deep learning
Object detection	YOLO	End-to-end detection alternative
Model explainability	Grad-CAM	Understand model predictions
Active learning	Uncertainty sampling	Improve training data
Model quantization	ONNX / INT8	Faster inference
Model benchmarking	PyTorch Profiler	Performance optimisation
Drift monitoring	Evidently	Monitor changing data
Experiment tracking	MLflow	Reproducible experiments
API serving	FastAPI	Production integration
Containerisation	Docker	Portable deployment

A particularly useful improvement is Grad-CAM. It can help visualise which regions of a cropped face influenced the mask classifier's prediction. This is useful for investigating whether the model is learning actual mask-related features or relying on background and dataset biases.

3. Build two alternative AI architectures
A professional engineer should understand that there isn't only one way to solve this problem.
Architecture A
Two-stage computer vision pipeline
Input video
YuNet face detector
MobileNetV3 classifier
Three-class predictions
Advantages
- Modular and easier to debug.
- Separate detection and classification evaluation.
- Easier to replace individual models.

Architecture B
End-to-end object detection
Input video
YOLO object detection model
Face/mask bounding boxes + class labels
Advantages
- Single model inference pipeline.
- Potentially faster processing.
- Useful for edge deployment.
- Can detect multiple faces in one pass.

My recommendation: Build Architecture A first to understand the entire computer vision lifecycle. Then build Architecture B and benchmark both. Don't assume YOLO is automatically faster or more accurate; measure it on the same test set and hardware.
4. Advanced features I would add
These six additions would give your project a much stronger engineering foundation.
A. Model explainability








modulabs.co.kr


Use Grad-CAM to visualise the areas influencing predictions.

Example:
- Is the model looking at the nose and mouth?
- Is it mistakenly learning background colours?
- Is the prediction influenced by lighting?
Libraries: PyTorch, Captum.
B. Active learning pipeline








medium.com


Instead of manually labelling thousands of images, build a workflow that:
1. Finds uncertain predictions.
2. Selects low-confidence samples.
3. Sends them for human review.
4. Adds verified labels to the dataset.
5. Retrains the model.
6. Compares the new model with the previous version.
This demonstrates practical machine learning engineering.
C. Model optimisation
Explore:
- ONNX export.
- ONNX Runtime.
- FP16 inference.
- INT8 quantisation.
- Batch inference.
- CPU versus GPU benchmarking.
Your objective is to improve inference speed without sacrificing too much classification quality.
D. Model drift monitoring
Monitor whether performance changes when the input data changes.

For example:
- New mask designs.
- Different camera quality.
- Different lighting.
- Different face angles.
- Different environments.
Use MLflow and Evidently for experiment tracking and data/model monitoring.
E. Automated testing
Build tests for:
- Invalid images.
- Empty images.
- Corrupt image files.
- No faces detected.
- Multiple faces.
- Low-confidence predictions.
- API failures.
- Model loading failures.
Use Pytest and GitHub Actions.
F. Edge AI deployment








de.fiverr.com


Eventually deploy an optimised model to an edge device such as an NVIDIA Jetson.

This demonstrates that you understand AI deployment beyond running Python scripts on a laptop.
5. Professional dashboard design
I would create a Streamlit dashboard with five sections.








softlogic.ai


Dashboard section	Functionality
Overview	Total detections and class distribution
Live Detection	Webcam and video inference
Image Analysis	Upload and analyse images
Model Performance	Accuracy, F1, confusion matrix and latency
Reports	Export aggregated CSV/PDF reports

Example analytical indicators:
Total detections1,250
Illustrative data


Correct mask78%
Illustrative data


Incorrect mask12%
Illustrative data


No mask10%
Illustrative data



These are example figures, not actual model measurements.
6. Enterprise-level architecture
Eventually, I would structure the platform like this:
Video / Image / Webcam Sources

Input Processing Service
Validation, resizing, preprocessing
AI Inference Service
Face detection + mask classification + tracking
FastAPI
REST endpoints

Event Processor
Aggregated results


Analytics and Monitoring
PostgreSQL · MLflow · Prometheus
Streamlit Dashboard / Reports


You don't need microservices, Kubernetes or distributed infrastructure at the beginning. Start with a well-structured modular Python application and introduce these technologies when there is a real engineering reason.
7. My recommended final feature roadmap
Here is how I would prioritise the work.
Priority	Feature	Level
1	Three-class mask detection	Core
2	Multiple face detection	Core
3	Real-time webcam/video	Core
4	Confidence and uncertainty	Core
5	Analytics dashboard	Intermediate
6	Face tracking with anonymous IDs	Intermediate
7	Grad-CAM explainability	Advanced
8	FastAPI and Docker	Advanced
9	Active learning	Advanced
10	MLflow and model drift	Advanced
11	ONNX and quantisation	Advanced
12	Edge deployment	Expert

One important design decision: use anonymous temporary tracking IDs, not face recognition or identity matching. Process video locally where possible, obtain appropriate consent, avoid storing identifiable footage, and provide aggregated analytics. In a UK deployment, assess data protection requirements before collecting or retaining any personal data.
