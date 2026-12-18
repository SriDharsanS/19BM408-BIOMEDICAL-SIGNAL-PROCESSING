# DESIGN OF DIGITAL CHEBYSHEV LOW PASS FILTER USING BILINEAR TRANSFORMATION

# AIM:
To design a digital Chebyshev low pass filter using the bilinear transformation method in MATLAB satisfying the following constraints:

0.8≤∣H(ω)∣≤1.0;0≤ω≤0.2π

∣H(ω)∣≤0.2;0.32π≤ω≤π
Assume sampling period T=1second.

# APPARATUS REQUIRED :

MATLAB software
  
Computer system
  
Given Specifications

Passband edge frequency:

ω_p=0.2π

Stopband edge frequency:

ω_s=0.32π

Passband ripple:

A_p=-20〖log⁡〗_10 (0.8)≈1.94" dB"

Stopband attenuation:

A_s=-20〖log⁡〗_10 (0.2)≈13.98" dB"

Sampling period:

T=1" second"

# Theory:

Chebyshev filters provide a sharper transition between passband and stopband compared to Butterworth filters but allow ripples in the passband (Type-I).
The bilinear transformation converts an analog filter into a digital filter using:

s=2/T  (1-z^(-1))/(1+z^(-1) )

Frequency pre-warping is required to compensate for frequency warping introduced by bilinear transformation.
Steps involved:
Prewarp the digital frequencies.
Design an analog Chebyshev filter.
Convert it into a digital filter using bilinear transformation.
Plot magnitude and phase response.

# ALGORITHM :

1)Specify passband and stopband edge frequencies.

2)Convert digital frequencies into analog frequencies using pre-warping.

3)Calculate filter order using Chebyshev approximation.

4)Design analog Chebyshev low pass filter.

5)Convert analog filter to digital filter using bilinear transformation.

6)Plot frequency response using freqz.

7)Verify that the designed filter meets the given constraints.

# MATLAB CODE :
~~~
clear all; 
clc;
 
AP=0.8;      % Gain at passband edge frequency 
AS=0.2;      % Gain at stopband edge frequency 
PEF_D=0.2*pi;     % Passband edge digital frequency 
SEF_D=0.32*pi;     % Stopband edge digital frequncy 
T=1;      % Sampling time 
alpha_P=-20*log10(AP)    % Passband attenuation in dB 
alpha_S=-20*log10(AS)    % Stopband atenuation on dB 
 
PEF_A=(2/T)*tan(PEF_D/2) 
SEF_A=(2/T)*tan(SEF_D/2) 
 
[N,CF]=cheb1ord(PEF_A,SEF_A,alpha_P,alpha_S,'s') % Order and cutoff frequency 
 
[Bn,An]=cheby1(N,alpha_P,1,'s');   % Normalised transfer function 
display('Normalized Transfer Function is,') 
Hsn=tf(Bn,An) 
 
[B,A]=cheby1(N,alpha_P,CF,'s');   % Unnormalised transfer function 
display('Unnormalised Transfer Function is,') 
Hs=tf(B,A) 

[num,den]=impinvar(B,A,1/T);      % Digital Transfer Function
display('Digital Transfer Function is,') 
Hz=tf(num,den,T) 

w=0:pi/16:pi; 
display('Frequency Response is,') 
Hw=freqz(num,den,w)    %Frequency response
display('Magnitude Response is,') 
Hw_mag=abs(Hw)         %Magnitude response
plot(w/pi,Hw_mag,'k');grid; 

title('Magnitude Response of Chebyshev 3rd order Lowpass Filter','fontweight','b'); 
xlabel('Normalised frequency, \omega/\pi','fontweight','b'); 
ylabel('Magnitude','fontweight','b');
~~~
# OUTPUT GRAPH :
<img width="920" height="708" alt="image" src="https://github.com/user-attachments/assets/a672945c-3f89-45e3-a15b-92c51e516e1e" />

# RESULT:
A digital Chebyshev low pass filter satisfying the given specifications was successfully designed using the bilinear transformation method and its frequency response was verified using MATLAB.
