 Vehicle Detection & Surveillance Report Generator
This project uses YOLOv8 and Gradio to analyze surveillance videos, detect vehicles (cars, motorcycles, and trucks), and automatically generate a **PDF summary reportof all detections.
It’s a simple yet powerful tool for traffic analysis, parking monitoring, or AI-based surveillance systems.

Features
✅ Detects **Cars, Motorcycles, and Trucks** using YOLOv8
🚫 Excludes **Trains** automatically
📊 Generates a detailed **PDF Report** with timestamps and object counts
🖼️ Built-in **Gradio UI** for easy video upload and result download
🧠 Uses **AI-powered object detection** (Ultralytics YOLOv8)

Tech Stack

Component                  Description                         

Python               Core programming language           
Gradio               Web-based user interface            
OpenCV               Video frame processing              
Ultralytics YOLOv8   Object detection model              
ReportLab            PDF report generation               
Tempfile & OS        File handling and report management 

Folder Structure
vehicle-detection-report/
│
├── main.py                  # Main project file
├── requirements.txt         # List of dependencies
├── README.md                # Project documentation
└── sample_videos/           # (Optional) Folder for testing videos

 Installation
Clone the repository

```bash
git clone https://github.com/<your-username>/vehicle-detection-report.git
cd vehicle-detection-report
```

2 Create a virtual environment (recommended)

```bash
python -m venv venv
source venv/bin/activate     # For Linux/Mac
venv\Scripts\activate        # For Windows

 3️⃣ Install dependencies
bash
pip install -r requirements.txt
4️⃣ Run the app
```bash
python main.py
```
How It Works

1. Upload a `.mp4` surveillance video.
2. The app analyzes frames every 2 seconds using **YOLOv8**.
3. It detects and counts **cars, motorcycles, and trucks**.
4. A PDF report is automatically generated showing:

   * Time-based detections
   * Summary count of each vehicle type

 Example Output (PDF Report)

Title: Surveillance Summary Report
Content:

00:00:10 — Car, Motorcycle  
00:00:24 — Truck  

Summary of Detected Objects:
Cars: 5
Motorcycles: 3
Trucks: 2

Requirements
* Python 3.8 or above
* YOLOv8 model file (`yolov8n.pt`)
* Libraries:
  gradio
  ultralytics
  opencv-python
  reportlab
  
 🌐 Gradio Web Interface

Once launched, open your browser to:`http://127.0.0.1:7860`
You’ll see a clean UI to:
* Upload your video
* Generate and download the PDF report
 🧑‍💻 Developer
 Suriya Vijay M B
* Engineering Student | Frontend & AI Enthusiast
* Campus Ambassador at Honeywell
* Active Member of KLN IRP (Innovation Research Park)

Email: mbsuriyavijay2005@gmail.com
🌟 Future Enhancements
* Add person and helmet detection
* Include speed estimation
* Enable cloud-based video storage and reports
* Multi-language report generation.
  
 License

This project is open-source and available under the **MIT License**.

Would you like me to also create a requirements.txt file for this project (so you can upload it with the README)?
