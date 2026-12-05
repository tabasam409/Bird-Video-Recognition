# 🐦 Bird Video Recognition with YOLOv8

![Python](https://img.shields.io/badge/Python-3.8+-3776AB?logo=python&logoColor=white)
![YOLOv8](https://img.shields.io/badge/YOLOv8-Ultralytics-00FFFF?logo=yolo&logoColor=black)
![OpenCV](https://img.shields.io/badge/OpenCV-4.8+-5C3EE8?logo=opencv&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green.svg)

An automated bird detection and recognition pipeline for video footage built using **Ultralytics YOLOv8** and **OpenCV**.

![Bird Detection Preview](different.png)

## ✨ Features
- Frame-by-frame bird detection on video input (Birds.mp4) using pre-trained yolov8n.pt
- Fast inference suitable for real-time wildlife monitoring experiments
- Visual detection previews and bounding-box rendering

## 🛠️ Project Structure
`	ext
Bird-Video-Recognition/
├── Bird_vedio_recongntion.ipynb  # YOLOv8 video detection notebook
├── Birds.mp4                     # Sample bird test video
├── yolov8n.pt                    # YOLOv8 nano weights
├── different.png                 # Sample detection output
├── requirements.txt              # Python dependencies
└── LICENSE                       # MIT License
`

## 🚀 Getting Started
`ash
git clone https://github.com/tabasam409/Bird-Video-Recognition.git
cd Bird-Video-Recognition
pip install -r requirements.txt
jupyter notebook Bird_vedio_recongntion.ipynb
`

## 👤 Author
**Tabasam Imdad** — [GitHub](https://github.com/tabasam409)
