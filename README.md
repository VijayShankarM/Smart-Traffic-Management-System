🚦 Smart Traffic Management System using YOLOv8
📌 Project Overview
This project aims to develop an intelligent traffic management system that uses YOLOv8 for real-time vehicle detection and emergency vehicle prioritization. The system analyzes traffic density and dynamically controls traffic signals to reduce congestion and provide faster clearance for emergency vehicles.

🎯 Objectives
Detect vehicles using YOLOv8
Identify emergency vehicles (Ambulance, Fire Truck, Police)
Analyze traffic density in multiple directions
Automatically control traffic signals
Provide real-time monitoring through a web dashboard
🛠️ Technologies Used
Python
YOLOv8 (Ultralytics)
OpenCV
Flask (Web Interface)
HTML, CSS
⚙️ System Architecture
Input: Traffic camera images/videos
Processing: Image preprocessing using OpenCV
Detection: YOLOv8 model
Output:
Emergency vehicle detection
Traffic density analysis
Signal control
🚀 Features
Real-time vehicle detection
Emergency vehicle prioritization
Adaptive traffic signal control
Traffic density visualization
Web dashboard for monitoring
📊 Results
High accuracy vehicle detection
Faster signal switching for emergency vehicles
Reduced traffic congestion
▶️ How to Run the Project
1. Clone Repository
git clone https://github.com/your-username/your-repo-name.git
2. Install Requirements
pip install -r requirements.txt
3. Run Application
python app.py
📷 Output Screenshots
image Giving input feeds image Captures real-time video from multiple traffic cameras and converts it into frames for processing.�Enhances video quality using resizing, normalization, noise reduction, and contrast improvement image Uses YOLOv8 to detect vehicles with bounding boxes.�Separates emergency vehicles (ambulance, fire truck, police) from normal vehicles. image Analyzes traffic density, validates detections across frames, and decides between emergency priority or normal traffic flow.�Controls traffic signals dynamically based on decisions and displays results on a dashboard with data storage for monitoring
👩‍💻 Author
Vaishnavi K Mohanraj N Saran R Vijayshankar M

📜 License
This project is for educational purposes.
