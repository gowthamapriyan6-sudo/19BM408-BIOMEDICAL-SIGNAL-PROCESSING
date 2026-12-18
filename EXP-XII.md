# ECG Signal Analysis and QRS Detection using MATLAB
# AIM:

To analyze an ECG signal and detect QRS complexes using MATLAB.

# THEORY:

Electrocardiography (ECG) is a diagnostic technique used to measure the electrical activity of the heart. The ECG signal is generated due to the depolarization and repolarization of cardiac muscle cells during each heartbeat.
A typical ECG waveform consists of several components:

•	P wave – atrial depolarization

•	QRS complex – ventricular depolarization

•	T wave – ventricular repolarization

Among these components, the QRS complex has the highest amplitude and is the most significant feature used for detecting heart rate and cardiac abnormalities.
ECG signals are often affected by noise such as:

•	baseline wander

•	muscle noise

•	power-line interference (50 Hz)

Signal processing techniques are used to filter noise and extract useful features from ECG signals. One important technique is QRS detection, which identifies the location of ventricular depolarization peaks.
MATLAB provides functions such as findpeaks() that help detect QRS complexes automatically. Detecting QRS peaks allows biomedical engineers and doctors to calculate heart rate and identify arrhythmias.

# ALGORITHM :
1.	Load ECG signal data.
2.	Define the sampling frequency.
3.	Plot the ECG signal waveform.
4.	Apply a threshold-based method to detect QRS peaks.
5.	Mark the detected peaks on the ECG signal.
6.	Display the result.

# MATLAB CODE :

<img width="718" height="1280" alt="WhatsApp Image 2026-12-18 at 10 29 34 PM (1)" src="https://github.com/user-attachments/assets/063f9da1-f806-4cb7-85cf-f589352ca887" />

<img width="780" height="1280" alt="WhatsApp Image 2026-12-18 at 10 29 34 PM (2)" src="https://github.com/user-attachments/assets/012c9d16-1cd4-48dc-ac10-389fc8b27a7c" />

<img width="706" height="1280" alt="WhatsApp Image 2026-12-18 at 10 29 35 PM" src="https://github.com/user-attachments/assets/028412d0-22cd-4a61-9b16-d02b154256c7" />

# OUTPUT GRAPH :

<img width="1280" height="906" alt="WhatsApp Image 2026-12-18 at 10 29 34 PM" src="https://github.com/user-attachments/assets/7bf17a60-3cb3-4e95-96c6-197e16a316a7" />

# RESULT :
The ECG signal was analyzed and QRS complexes were successfully detected using MATLAB.

