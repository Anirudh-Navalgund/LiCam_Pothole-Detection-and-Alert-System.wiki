**Camera Test Output Results:**
- **Camera used:** Logitech 1080p Webcam
- Trained YOLO-v8n model on publicly available pothole dataset.
- Got an accuracy score of ~94% (in well-lit scenarios) after training for 125 epochs.

***
## Detection of potholes using camera (YOLOv8) in well-lit conditions
### An instance of pothole at the right with audio alert "Pothole at right, Keep left"  
<img src="https://github.com/user-attachments/assets/2250dc48-0314-414f-8145-73bff1003ea2" width="50%" />  
 
### An instance of pothole at the left with audio alert "Pothole at left, Keep right"  
<img src="https://github.com/user-attachments/assets/4188924b-ba8a-4c98-805a-c0e259ca260f" width="50%" />  

### An instance of pothole at center with audio alert "Pothole at center, Slow down"  
<img src="https://github.com/user-attachments/assets/6d75e17a-925a-4b8e-a0f2-ad3d681653c1" width="50%" />  

***

## An instance where detection through camera resulted in false positive in low light conditions
<img src="https://github.com/user-attachments/assets/a774248d-20d1-4880-8aa7-cf2ecdc5e41b" width="75%" />  

### This calls for the need of 2D LiDAR to accurately detect potholes even in low-light conditions eliminating false positives.  

***

**Here is a demo output of our model, used on a sample video:** https://drive.google.com/file/d/1aM0CYUQNZXgVy8fOt_O1UVs-nEj54-j6/view?usp=drive_link
