# Power Spectral Analysis of EEG Signal
# AIM :

To perform spectral analysis of an EEG signal using FFT in MATLAB.

# THEORY :

EEG signals contain multiple frequency components that correspond to different brain activities. Spectral analysis is a technique used to identify the distribution of signal power across different frequency components.
The Fast Fourier Transform (FFT) is an efficient algorithm used to compute the Discrete Fourier Transform (DFT). It converts the signal from the time domain into the frequency domain, allowing us to observe the dominant frequencies present in the EEG signal.
The mathematical expression for the Discrete Fourier Transform is:

X(k)=∑_(n=0)^(N-1)▒〖x(n)〗 e^(-j2πkn/N)

where:
x(n)= input signal
X(k)= frequency spectrum
N= number of samples
Using FFT, the computational complexity is reduced from N² operations to N log₂ N operations, making it suitable for real-time biomedical signal analysis.
Spectral analysis helps in identifying EEG rhythms such as alpha and beta waves, which are important in neurological studies, sleep analysis, and brain-computer interface systems.

# ALGORITHM :
1)Load EEG signal data.
2)Define the sampling frequency.
3)Apply FFT to convert the signal to the frequency domain.    
4)Compute magnitude spectrum.
5) Plot the power spectrum.
6) Identify dominant frequency components.

# MATLAB CODE :
~~~
% EEG Spectral Analysis using Welch Method

load('EEGdata.mat');	% EEG and fs
fs = double(fs);	% ensure fs is double

% Welch parameters
nfft = 512;	% FFT length
window = hamming(nfft);	% Hamming window
noverlap = nfft/2;	% 50% overlap

% Compute PSD
[Pxx,f] = pwelch(EEG,window,noverlap,nfft,fs);

% Plot PSD
figure;
plot(f,10*log10(Pxx));
xlabel('Frequency (Hz)'); ylabel('Power/Frequency (dB/Hz)');
title('EEG Power Spectral Density (Welch Method)');
grid on;

~~~

<img width="1600" height="944" alt="WhatsApp Image 2026-12-18 at 9 46 01 PM" src="https://github.com/user-attachments/assets/155df54c-e7e1-40a0-b67b-8049432db7bb" />

<img width="957" height="1398" alt="WhatsApp Image 2026-12-18 at 9 46 01 PM (1)" src="https://github.com/user-attachments/assets/2ffd7766-9d95-484a-bad1-14199e8971be" />

# OUTPUT GRAPH :

<img width="1599" height="1594" alt="WhatsApp Image 2026-12-18 at 9 46 02 PM" src="https://github.com/user-attachments/assets/51f0c8ca-137f-43ed-b816-fc28f3793178" />


# RESULT :
The EEG signal spectrum was successfully obtained using FFT and frequency components were analyzed.

