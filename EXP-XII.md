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
~~~
% ECG Signal Analysis in MATLAB

% Step 1: Load the ECG signal
load('ecg.mat'); % or use your own ECG data
fs = 360; % Sampling frequency in Hz
t = (0:length(ecg)-1)/fs;

% Step 2: Plot the raw ECG signal
figure;
plot(t, ecg);
title('Raw ECG Signal');
xlabel('Time (s)');
ylabel('Amplitude (mV)');

% Step 3: Filter the signal (remove noise & baseline)
ecg_filt = bandpass(ecg, [0.5 40], fs);

% Step 4: Detect R-peaks
[~, locs_R] = findpeaks(ecg_filt, 'MinPeakHeight', 0.5, 'MinPeakDistance', 0.25*fs);

% Step 5: Calculate Heart Rate
RR_intervals = diff(locs_R)/fs; % in seconds HR = 60 ./ RR_intervals; % in bpm Avg_HR = mean(HR);

% Step 6: Plot filtered ECG with R-peaks figure;
plot(t, ecg_filt); hold on;
plot(locs_R/fs, ecg_filt(locs_R), 'ro');
title(['Filtered ECG Signal with R-peaks | Avg HR = ', num2str(Avg_HR, '%.2f'), ' bpm']); xlabel('Time (s)');
ylabel('Amplitude (mV)'); legend('Filtered ECG','R-peaks');

% Step 7: Display Results
disp(['Average Heart Rate = ', num2str(Avg_HR, '%.2f'), ' bpm']);

~~~

<img width="957" height="1319" alt="WhatsApp Image 2026-12-18 at 9 47 24 PM" src="https://github.com/user-attachments/assets/9ba3760d-2f26-4e40-88f8-f8b5ffcdc69f" />

<img width="863" height="1324" alt="WhatsApp Image 2026-12-18 at 9 47 25 PM" src="https://github.com/user-attachments/assets/393e0677-3490-411f-8867-0b46cd4d3feb" />

# OUTPUT GRAPH :

<img width="1389" height="1600" alt="WhatsApp Image 2026-12-18 at 9 47 25 PM (1)" src="https://github.com/user-attachments/assets/9b1c620a-0292-400a-975d-c03273adb1fe" />

# RESULT :
The ECG signal was analyzed and QRS complexes were successfully detected using MATLAB.

