Rehabilitation for Wrist and Finger Therapy using Computer Vision-

This project presents a computer vision–based rehabilitation system for analyzing wrist and finger movements in real time using a standard webcam. The system leverages MediaPipe hand landmark detection to track hand kinematics and extract clinically relevant metrics such as joint angles, finger opposition distances, and fist clenching patterns.
The goal is to provide a low-cost, non-invasive, and automated solution for monitoring hand rehabilitation exercises, generating quantitative reports, and enabling objective assessment of hand mobility.

System Workflow
1. Live Hand Video Capture
2. Hand Landmark Detection & Tracking (MediaPipe Hands)
3. Hand Gesture and Wrist Motion Detection
4. Smoothing and Calibration of Landmarks
5. Extraction of Joint Angles and Opposition Metrics
6. Data Logging and Real-time Visualization
7. Statistical Analysis and Report Generation

Live Hand Video Capture
* Initializes webcam input at 800×600 resolution
* Applies horizontal frame flipping for natural user interaction
* Automatically detects left or right hand
* Processes frames in real time for smooth tracking

Hand Landmark Detection & Tracking
* Uses MediaPipe Hands to detect 21 hand landmarks
* High detection and tracking confidence thresholds (0.85) ensure reliability
* Extracts 3D landmark coordinates for accurate joint and wrist analysis

Smoothing and Calibration
* Applies Exponential Moving Average (EMA) smoothing
    * Smoothing factor: α = 0.7
* Reduces jitter and noise in landmark trajectories
* Calibrates distances using a hand-width reference (assumed 80 mm) for real-world metric estimation

Movement & Gesture Analysis

Wrist Movements
* Wrist Flexion
* Wrist Extension
* Radial Deviation
* Ulnar Deviation

Finger & Hand Gestures
* Fist Clenching
* Thumb–Finger Opposition
* Individual Finger Joint Analysis

Joint Angle & Metric Extraction
The system computes clinically relevant metrics, including:
* Thumb joints:
    * CMC (Carpometacarpal)
    * MCP (Metacarpophalangeal)
    * IP (Interphalangeal)
* Finger joints (Index, Middle, Ring, Little):
    * MCP
    * PIP (Proximal Interphalangeal)
    * DIP (Distal Interphalangeal)
* Opposition metrics:
    * Distance between thumb tip and finger tips
    * Minimum distance of 0 mm indicates full opposition
* Fist clenching metric:
    * Distance between palm base and DIP joint of the middle finger
All measurements are computed in millimeters and degrees.

Data Logging & Real-Time Visualization
* Stores all joint angles and distances as time-series data
* Overlays real-time feedback on the live video feed
* Plots movement trends dynamically during sessions
* Automatically saves plots at the end of each session

Statistical Analysis & Report Generation
At the end of each session, the system generates:
* Excel files containing raw time-series data
* PDF summaries with statistical insights
* Visualization plots for each movement and joint
Statistical Metrics
* Mean: Average movement across the session (mobility consistency)
* Maximum: Peak range achieved (flexibility and progress)
* Minimum: Lowest movement range (stiffness or limitation)

Software Architecture
Backend
* Real-time video capture and processing
* Landmark analysis and metric computation
* Data storage and report generation
Technologies Used
* OpenCV (cv2)
* MediaPipe Hands
* NumPy
* Pandas
* SciPy (find_peaks)
* Matplotlib
* Python standard libraries (time, math, os)

Frontend
* Web-based interface for live feed and results
* Session control and visualization display
Technologies Used
* Flask (Python)
* HTML, CSS, JavaScript
* Jinja2 templating
* Bootstrap (optional for responsive UI)


