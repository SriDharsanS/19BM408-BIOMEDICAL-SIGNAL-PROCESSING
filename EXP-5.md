# DESIGN OF DIGITAL BUTTERWORTH LOW PASS FILTER USING BILINEAR TRANSFORMATION
# Aim:

To design a digital Butterworth low pass filter using the bilinear transformation method in MATLAB satisfying the given constraints:

0.707≤∣H(ω)∣≤1.0;0≤ω≤0.2π

∣H(ω)∣≤0.08;0.4π≤ω≤π

Assume sampling period T=1second. 

# APPARATUS REQUIRED :
MATLAB software
Computer system

Given Specifications

Passband edge frequency:

ω_p=0.2π

Stopband edge frequency:

ω_s=0.4π

Passband ripple:

A_p=-20〖log⁡〗_10 (0.707)=3" dB"

Stopband attenuation:

A_s=-20〖log⁡〗_10 (0.08)≈21.94" dB"

Sampling period:

T=1" second"

# THEORY :
The Butterworth filter is a maximally flat magnitude filter with no ripples in the passband and stopband.
The bilinear transformation converts an analog filter into a digital filter using the relation:

s=2/T  (1-z^(-1))/(1+z^(-1) )

Frequency pre-warping is done to compensate for frequency distortion introduced by bilinear transformation.
The steps involved are:

1)Prewarp digital frequencies to analog frequencies.  

2)Design analog Butterworth filter.
  
3)Convert analog filter into digital filter using bilinear transformation.
  
4)Plot magnitude and phase response.

# ALGORITHM :

1.	Specify passband and stopband edge frequencies.
2.	Convert digital frequencies to analog frequencies using pre-warping.
3.	Compute filter order and cutoff frequency using Butterworth approximation.
4.	Design analog Butterworth low pass filter.
5.	Convert analog filter into digital filter using bilinear transformation.
6.	Plot frequency response using freqz.
7.	Verify whether the filter satisfies the given constraints.

# MATLAB CODE :
~~~
clear all; 
clc; 
 
AP=0.707;     % Gain at passband edge frequency 
AS=0.08;     % Gain at stop band edge frequency 
PEF_D=0.2*pi;     % Passband edge digital frequency 
SEF_D=0.4*pi;     % Stop band edge digital frequency 
T=1;      % Sampling time 
alpha_P=-20*log10(AP)    % Passband attenuation in dB 
alpha_S=-20*log10(AS)    % Stop band attenuation in dB 
 
PEF_A=(2/T)*tan((PEF_D/2)) 
SEF_A=(2/T)*tan((SEF_D/2))
 
[N,CF]=buttord(PEF_A,SEF_A,alpha_P,alpha_S,'s')        % Order and cutoff frequency

[Bn,An]=butter(N,,1,'s');    % Normalized Transfer Function 
display('Normalized Transfer Function is,') 
Hsn=tf(Bn,An) 

[B,A]=butter(N,CF,'s');      % Unnormalized Transfer Function 
display('Unnormalised Transfer Function is,') 
Hs=tf(B,A) 

[num,den]=bilinear(B,A,1/T);  % Digital Transfer Function  
display('Digital Transfer Function is,') 
Hz=tf(num,den,T) 

w=0:pi/16:pi; 
display('Frequency Response is,') 
Hw=freqz(num,den,w)    % Frequency response
display('Magnitude Response is,') 
Hw_mag=abs(Hw)         % Magnitude response 
plot(w/pi,Hw_mag,'k');grid;  
 
title('Magnitude Response of Butterworth 3rd order Lowpass Filter','fontweight','b'); 
xlabel('Normalised frequency, \omega/\pi','fontweight','b'); 
ylabel('Magnitude','fontweight','b');
~~~
<img width="1599" height="803" alt="WhatsApp Image 2026-12-18 at 9 34 56 PM" src="https://github.com/user-attachments/assets/b7ee2fc6-8338-4e4f-b6f1-7288899762e2" />
<img width="974" height="1600" alt="WhatsApp Image 2026-12-18 at 9 34 57 PM" src="https://github.com/user-attachments/assets/cdcb83fc-0c3c-4ad8-acc0-b7776815c0a4" />

# OUTPUT GRAPH :
<img width="1256" height="1600" alt="WhatsApp Image 2026-12-18 at 9 34 57 PM (1)" src="https://github.com/user-attachments/assets/0ff81dbd-690e-4504-9355-0a299c713c8e" />

# RESULT:
A digital Butterworth low pass filter satisfying the given constraints was successfully designed using the bilinear transformation method and its frequency response was verified using MATLAB.



