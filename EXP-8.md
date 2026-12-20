# HAMMING WINDOW BASED FIR FILTER DESIGN
# AIM :
To design a Low Pass FIR filter using Hamming Window and study its frequency characteristics.
# THEORY:

Hamming window is defined as:

w(n)=0.54-0.46cos⁡(2πn/N)

Characteristics:
Reduced side lobes

Better stopband attenuation (~41 dB)

Slightly wider main lobe than rectangular

Reduced ripple

Design Equation:

h(n)=h_d (n)⋅w(n)

Where hd(n) is ideal impulse response.

# ALGORITHM:
1.	Choose N and ωc
2.	Compute ideal impulse response
3.	Generate Hamming window
4.	Multiply and obtain h(n)
5.	Plot magnitude & phase

# MATLAB CODE :
~~~
clc;
clear;
close all;


% Specifications
N = 7;	% Filter order
wc = 0.8*pi;		% Cutoff frequency
M = N/2;	% Midpoint

n = 0:N;


% Ideal high-pass filter impulse response
hd = zeros(1, N+1);
for k = 1:length(n)
  if n(k) == M
    hd(k) = 1 - wc/pi;
  else
    hd(k) = -sin(wc*(n(k)-M)) / (pi*(n(k)-M));
  end
end


% Hamming window
w = 0.54 - 0.46*cos(2*pi*n/N);
 

% Actual FIR HPF
h = hd .* w;

% Display Results disp('Impulse Response h(n):');
disp(h);

% Frequency Response
[H, w_freq] = freqz(h, 1, 512);


% Plot Magnitude
figure;
subplot(2,1,1);
plot(w_freq/pi, abs(H), 'LineWidth',1.5);
title('Magnitude Response of FIR High-Pass Filter');
xlabel('\omega/\pi'); ylabel('|H(\omega)|'); grid on;

% Plot Phase
subplot(2,1,2);
plot(w_freq/pi, angle(H), 'LineWidth',1.5);
title('Phase Response');
xlabel('\omega/\pi'); ylabel('Phase (radians)'); grid on;

~~~

<img width="1285" height="1600" alt="WhatsApp Image 2026-12-18 at 9 38 46 PM" src="https://github.com/user-attachments/assets/fdffad6d-c2dc-47e7-892a-94bc33f74f76" />

<img width="1008" height="1600" alt="WhatsApp Image 2026-12-18 at 9 38 46 PM (1)" src="https://github.com/user-attachments/assets/07c57118-324a-4b6c-9055-9a8559a93220" />

# OUTPUT GRAPH :

<img width="1323" height="1600" alt="WhatsApp Image 2026-12-18 at 9 38 47 PM" src="https://github.com/user-attachments/assets/447e5324-e151-461b-8922-7ef92f2e3b7b" />

<img width="1600" height="1458" alt="WhatsApp Image 2026-12-18 at 9 38 47 PM (1)" src="https://github.com/user-attachments/assets/96c0b22f-be9e-4c6e-966b-4c9b764382d0" />

# RESULT :
The FIR filter was designed using Hamming window .

