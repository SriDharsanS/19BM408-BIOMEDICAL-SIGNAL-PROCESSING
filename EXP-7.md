# RECTANGULAR WINDOW BASED FIR FILTER DESIGN
# AIM :
To design a Low Pass FIR filter using Rectangular Window and analyze its magnitude and phase response using MATLAB.
# Theory :
Rectangular Window
The Rectangular window is defined as:
        w(n)=1≤n≤N
Characteristics:
Narrowest main lobe

Highest side lobes

High ripple (Gibbs phenomenon)

Sharp transition width

It simply truncates the ideal impulse response.

Design Equations
Ideal Low Pass Impulse Response:

h_d (n)=(sin⁡ω_c (n-α))/(π(n-α))

Where:

α=N/2

Actual filter:

h(n)=h_d (n)⋅w(n)

# ALGORITHM :
1.	Choose filter order N
2.	Choose cutoff frequency ωc
3.	Generate ideal impulse response
4.	Generate rectangular window
5.	Multiply both
6.	Plot frequency response

# MATLAB CODE :
~~~
Clear all;
Clc;
Wc1 = .4*pi;
Wc2 = .65*pi;

N=7
Hd = zeros(1,N); a = (N-1)/2;
Hna = 1-((wc2-wc1)/pi;

K=1:1:((N-1)/2);
n = k-1-((N-1)/2);
hd(k) = (sin(wc1*n) - sin (wc2*n))./(pi*n);
hn(k) = hd(k);
Hn = [hn hna]

a = (N-1)/2;
w = 0:pi/16:pi;

Hw1=hna*exp(-j*w*a);
Hw2=0;
For m=1:1:a
        Hw3=hn(m)*((exp(j*w*(1-m))) + (exp(-j*w*(1-m+2*a))));
        Hw2= Hw2+Hw3;

End
Hw=Hw2+Hw3
 


H_mag=abs(Hw)
Plot(w/pi,H_mag, ‘k’); grid;
Title(‘Magnitude response’, ‘font weight’ , ‘b’); xlabel(‘Normalised frequency,\omega/\pi’, ‘font weight’, ‘b’);
ylabel (‘Magnitude’, ‘font weight’, ‘b’);

~~~

<img width="1600" height="1364" alt="WhatsApp Image 2026-12-18 at 9 37 27 PM" src="https://github.com/user-attachments/assets/478e3f00-4f26-4f8a-a73c-be24ffdb21e3" />

<img width="1010" height="1600" alt="WhatsApp Image 2026-12-18 at 9 37 27 PM (1)" src="https://github.com/user-attachments/assets/db8ab0bd-ee60-4078-9ca3-a92a1cd5d1b8" />

# OUTPUT GRAPH :

<img width="1240" height="1600" alt="WhatsApp Image 2026-12-18 at 9 37 28 PM" src="https://github.com/user-attachments/assets/48f3f36a-33ab-4cbd-a692-2b54e95486c7" />

# RESULT :
The FIR filter was designed using Rectangular window.
