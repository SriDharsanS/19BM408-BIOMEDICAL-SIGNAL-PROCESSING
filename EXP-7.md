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
# OUTPUT GRAPH :
<img width="469" height="484" alt="image" src="https://github.com/user-attachments/assets/f28f46bc-dfc7-4f59-9375-5890451e415c" />

# RESULT :
The FIR filter was designed using Rectangular window.
