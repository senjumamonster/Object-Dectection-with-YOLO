YOLO Object Detection
📌 Overview
This project demonstrates object detection using YOLO (You Only Look Once), a state-of-the-art real-time detection algorithm. YOLO processes an image in a single forward pass, predicting bounding boxes and class probabilities simultaneously, making it fast and efficient.

⚙️ Features
Real-time object detection on images and video streams

Support for multiple YOLO versions (YOLOv5, YOLOv8, etc.)

Easy-to-use training and inference scripts

Custom dataset support

🛠️ Installation
Clone the repository and install dependencies:

bash
git clone https://github.com/your-username/yolo-object-detection.git
cd yolo-object-detection
pip install -r requirements.txt
🚀 Usage
1. Run Detection on an Image
bash
python detect.py --source path/to/image.jpg --weights yolov5s.pt --conf 0.4
2. Run Detection on a Video
bash
python detect.py --source path/to/video.mp4 --weights yolov5s.pt --conf 0.4
3. Train on Custom Dataset
bash
python train.py --data data.yaml --cfg yolov5s.yaml --weights yolov5s.pt --epochs 50
📂 Project Structure
Code
├── data/              # Dataset files
├── models/            # YOLO model configs
├── runs/              # Training and detection outputs
├── detect.py          # Script for inference
├── train.py           # Script for training
├── requirements.txt   # Dependencies
└── README.md          # Project documentation
🌍 Applications
Autonomous driving (vehicle & pedestrian detection)

Security surveillance

Medical imaging analysis

Retail automation & robotics
