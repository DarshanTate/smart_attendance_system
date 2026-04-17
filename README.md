# Smart Attendance System

A simple **Face Recognition Attendance System** built using Python, OpenCV, and Tkinter.  
It captures faces, trains a model, and marks attendance automatically.

---

## Features

- Register users with face data using webcam  
- Train face recognition model (LBPH)  
- Detect and recognize faces in real-time  
- Store attendance with date and time in CSV  
- Simple GUI using Tkinter  
- Password-protected training  

---

## Tech Stack

- Python  
- OpenCV (opencv-contrib-python)  
- Tkinter  
- NumPy, Pandas, Pillow  

---

## Project Structure


```
├── main.py
├── TrainingImage/
├── TrainingImageLabel/
│ ├── Trainner.yml
│ └── psd.txt
├── StudentDetails/
├── Attendance/
└── haarcascade_frontalface_default.xml
```


---

## How to Run

### 1. Install dependencies
```
pip install opencv-python opencv-contrib-python numpy pandas pillow
```

### 2. Add required file
```
Place `haarcascade_frontalface_default.xml` in the root directory.
```

### 3. Run the project
```
python main.py
```

---

## Default Password

```
Darshan
```

---

## Notes

- Webcam is required  
- Press `q` to stop capturing/attendance  
- Works best in good lighting  

---

## Author

Darshan Tate  
