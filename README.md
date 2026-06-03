# Traffic Speed Analytics

A real-time traffic monitoring and vehicle speed estimation system using YOLOv8 and ByteTrack.

## Features

* Vehicle Detection using YOLOv8
* Vehicle Tracking using ByteTrack
* Vehicle Speed Estimation
* Average Speed Calculation
* Median Speed Calculation
* Traffic Congestion Analysis
* CSV Report Generation
* TXT Report Generation
* Real-Time Dashboard

## Technologies

* Python
* OpenCV
* YOLOv8
* ByteTrack
* Pandas

## Workflow

1. Detect vehicles in video frames.
2. Track each vehicle using a unique ID.
3. Measure the time required to travel between two virtual lines.
4. Estimate vehicle speed.
5. Calculate traffic statistics:

   * Vehicle Count
   * Average Speed
   * Median Speed
   * Traffic State
6. Export reports.

## Output

* Traffic Dashboard
* CSV Analytics File
* TXT Traffic Report
* Annotated Video

## Future Improvements

* Camera Calibration
* Homography-Based Speed Estimation
* Multi-Camera Support
* Real-Time Deployment
* NSDI Integration

## Author

Muhammad Alsehoum
