# HANNING WINDOW BASED FIR FILTER DESIGN

# AIM:

To design a Low Pass FIR filter using Hanning (Hann) Window and analyze its response.
# THEORY :

Hanning window is defined as:

w(n)=0.5-0.5cos⁡(2πn/N)

Characteristics:

1)Smooth tapering at ends

2)Reduced spectral leakage

3)Moderate stopband attenuation (~31 dB)

4)Wider main lobe than Hamming

Design Equation:

h(n)=h_d (n)⋅w(n)

# ALGORITHM :
1.	Select N and ωc
2.	Compute ideal response
3.	Generate Hanning window
4.	Multiply and obtain FIR coefficients
5.	Plot response

# MATLAB CODE :
~~~
clc;
clear;
close all;


% Filter Specifications
N = 7;	% Filter order
wc = 0.8*pi;		% Cutoff frequency M = N/2;	% Midpoint
n = 0:N;


% Ideal High-Pass Filter Impulse Response
hd = zeros(1, N+1);
for k = 1:length(n)
  if n(k) == M
    hd(k) = 1 - wc/pi;	% Special case at center
  else
    hd(k) = -sin(wc*(n(k)-M)) / (pi*(n(k)-M));
  end
end
 

% Hanning Window
w = 0.5 - 0.5*cos(2*pi*n/N);


% Actual FIR HPF
h = hd .* w;

% Display coefficients
disp('Impulse Response h[n]: ');
disp(h);

% Frequency Response
[H, w_freq] = freqz(h, 1, 512);


%	FIGURE PLOTS


figure;


subplot(2,1,1);
plot(w_freq/pi, abs(H), 'LineWidth',1.5);
title('Magnitude Response of FIR High-Pass Filter (Hanning Window)');
xlabel('Normalized Frequency (\omega/\pi)');
ylabel('|H(\omega)|');
grid on;

subplot(2,1,2);
plot(w_freq/pi, angle(H), 'LineWidth',1.5);
title('Phase Response');
xlabel('Normalized Frequency (\omega/\pi)');
ylabel('Phase (radians)');
grid on;

~~~
# OUTPUT GRAPH :
<img width="694" height="522" alt="image" src="https://github.com/user-attachments/assets/c6237d66-6ffc-4026-8f6a-233626d933f9" />

# RESULT :
The FIR filter was designed using Hanning window.
