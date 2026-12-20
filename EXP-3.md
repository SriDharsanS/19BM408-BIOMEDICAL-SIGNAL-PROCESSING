# DIT–FAST FOURIER TRANSFORM (FFT) USING RADIX-2 ALGORITHM
# AIM:
To compute the Fast Fourier Transform (FFT) of a discrete-time signal using the Radix-2 Decimation-in-Time (DIT) algorithm using MATLAB.

# APPARATUS REQUIRED :
•	Computer / Laptop

•	MATLAB software

# Theory :
The Fast Fourier Transform (FFT) is a fast method of computing the Discrete Fourier Transform (DFT).
In the Radix-2 Decimation-in-Time (DIT) FFT:
	The input signal is divided first (decimated in time)
	The signal is split into even and odd indexed samples
	Smaller DFTs are computed
	Results are combined using butterfly operations
The Radix-2 DIT FFT requires the number of samples to be a power of 2:

N=2^m

This method reduces the computational complexity from:

DFT: N^2

FFT: N〖log⁡〗_2 N

Key Features of DIT-FFT :  
1) Decimation is done in time domain .

2) Input sequence is bit-reversed .
  
3) Output is in natural order  .
  
4) FFT is computed in log₂N stages.

# Algorithm :
1)Start the program

2)Define a discrete-time signal of length N=2^m

3)Rearrange the input in bit-reversed order

4)Apply FFT using Radix-2 DIT method

5)Compute the magnitude spectrum

6)Plot the FFT output

7)Stop the program

# MATLAB CODE:
~~~
clc;
clear;
close all;

% Input sequence
x = [1 2 3 4 5 6 7 8];
N = length(x);

% Check if N is power of 2
if mod(log2(N),1) ~= 0
	error('Length of input must be a power of 2');
end

% Bit reversal
n = 0:N-1;
bin_index = bitrevorder(n+1);
x = x(bin_index);

% FFT computation (Radix-2 DIT)
stages = log2(N);
X = x;


for stage = 1:stages
	m = 2^stage;
	half_m = m/2;
	Wm = exp(-1j*2*pi/m);
	for k = 0:(N/m - 1)
		for j = 0:half_m-1
			t = Wm^j * X(k*m + j + half_m + 1);
			u = X(k*m + j + 1);
			X(k*m + j + 1) = u + t;
			X(k*m + j + half_m + 1) = u - t;
		end
	end
end


% Magnitude and phase
magX = abs(X);
phaseX = angle(X);

% Plot input, magnitude, and phase

subplot(3,1,1);
stem(0:N-1, x, 'filled');
xlabel('n'); ylabel('Amplitude');
title('Input Sequence (Time Domain)');
grid on;

subplot(3,1,2);
stem(0:N-1, magX, 'filled');
xlabel('k'); ylabel('|X(k)|');
title('Magnitude Spectrum');
grid on;

subplot(3,1,3);
stem(0:N-1, phaseX, 'filled');
xlabel('k'); ylabel('Phase (radians)');
title('Phase Spectrum');
grid on;

~~~
<img width="791" height="1302" alt="WhatsApp Image 2026-12-18 at 9 31 45 PM" src="https://github.com/user-attachments/assets/e8b5c3d3-b56e-4343-a739-7b730a1e1eb2" />
<img width="1020" height="1600" alt="WhatsApp Image 2026-12-18 at 9 31 45 PM (1)" src="https://github.com/user-attachments/assets/1b5257a9-629c-4ddd-b313-b1bbdc8929db" />

# OUTPUT GRAPH :
<img width="1448" height="1600" alt="WhatsApp Image 2026-12-18 at 9 31 46 PM" src="https://github.com/user-attachments/assets/1fb72f89-618f-44a5-812a-54cbe4b4fa72" />
<img width="1003" height="1382" alt="WhatsApp Image 2026-12-18 at 9 31 46 PM (1)" src="https://github.com/user-attachments/assets/29d63673-cca6-448f-9ae5-eaf8be6d9a6e" />
<img width="1200" height="1375" alt="WhatsApp Image 2026-12-18 at 9 31 46 PM (2)" src="https://github.com/user-attachments/assets/2cf804d9-6d73-4d56-9264-80516702f905" />

# RESULT:
Thus, the Fast Fourier Transform of the given discrete-time signal was successfully computed using the Radix-2 Decimation-in-Time (DIT) FFT algorithm in MATLAB.


