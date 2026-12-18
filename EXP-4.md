# DIF–FAST FOURIER TRANSFORM (FFT) USING RADIX-2 ALGORITHM
 
# Aim :
To compute the Fast Fourier Transform (FFT) of a discrete-time signal using the Radix-2 Decimation-in-Frequency (DIF) algorithm using MATLAB.
  
# Apparatus / Software Required :
Computer / Laptop

MATLAB software

# Theory :
The Fast Fourier Transform (FFT) is an efficient algorithm used to compute the Discrete Fourier Transform (DFT).
In the Radix-2 Decimation-in-Frequency (DIF) FFT:
	The frequency components are split first
	The input signal is combined initially
	Decimation happens in the frequency domain
	Butterfly operations start with larger blocks and proceed to smaller blocks
The Radix-2 DIF FFT requires the signal length to be a power of 2:

N=2^m

Key Difference from DIT:

DIT → decimation in time, bit-reversed input
  
DIF → decimation in frequency, bit-reversed output

 Key Features of DIF-FFT:
 
Decimation is done in frequency domain

Input is in natural order

Output is in bit-reversed order

FFT computation is done in log₂N stages

Twiddle factors are applied after subtraction

#  Algorithm :
1)Start the program

2)Define a discrete-time signal with length N=2^m

3)Perform FFT using Radix-2 DIF method

4)Compute the magnitude spectrum

5)Plot the FFT output

6)Stop the program

# MATLAB CODE :
~~~
clc;
clear; 
x = [1, 2, 3, 4, 5, 6, 7, 8]; % Input sequence 
N = length(x); 
stages = log2(N); 

% Bit-reversal ordering 
bitrev = bitrevorder(0:N-1) + 1; 
X = x(bitrev); 

% DIF FFT Computation 

for stage = 1:stages 
	half = 2^(stage-1); 
	step = 2^stage; 
	for k = 0:half-1 
		twiddle = exp(-1j*2*pi*k/step); 
		for m = k+1:step:N 
			temp = X(m) + X(m+half); 
			diff = (X(m) - X(m+half)) * twiddle; 
			X(m) = temp; 
			X(m+half) = diff; 
		end 
	end 
end 

disp('Frequency Domain Output X(k):'); 
disp(X); 

% Magnitude and Phase 

magX = abs(X); 
phaseX = angle(X); 

% Plotting 

k = 0:N-1; 
subplot(2,1,1); 
stem(k, magX); 
title('Magnitude Spectrum'); 
xlabel('Frequency Index k'); 
ylabel('|X(k)|'); 


subplot(2,1,2); 
stem(k, phaseX); 
title('Phase Spectrum'); 
xlabel('Frequency Index k'); 
ylabel('∠X(k)');
~~~
# OUTPUT GRAPH :
<img width="855" height="717" alt="image" src="https://github.com/user-attachments/assets/eb550317-0807-44f5-9aaa-1f386d9cea3b" />

# RESULT :
Thus, the Fast Fourier Transform of the given discrete-time signal was successfully computed using the Radix-2 Decimation-in-Frequency (DIF) FFT algorithm in MATLAB.

