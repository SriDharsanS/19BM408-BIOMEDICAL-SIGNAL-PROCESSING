# GENERATION OF STANDARD DISCRETE-TIME SIGNALS
# AIM:
To generate and plot standard discrete-time signals using MATLAB.
# APPARATUS REQUIRED:
•	Computer / Laptop
•	MATLAB software
# THEORY:
Discrete-time signals are signals defined only at integer values of time (n).
These signals are basic building blocks in Digital Signal Processing (DSP) and are used for system analysis, filtering, and signal modeling.
Standard discrete-time signals include:
	Unit Impulse
	Unit Step
	Ramp
	Exponential
	Sinusoidal
	Damped Sinusoidal
In MATLAB, discrete-time signals are represented using vectors and plotted using the stem() command.
 Standard Discrete-Time Signals
 
🔹 1. Unit Impulse Signal
δ(n)={■(1,&n=0@0,&n≠0)┤

🔹 2. Unit Step Signal
u(n)={■(1,&n≥0@0,&n<0)┤

🔹 3. Ramp Signal
r(n)=n⋅u(n)

🔹 4. Exponential Signal
x(n)=a^n

🔹 5. Sinusoidal Signal
x(n)=sin⁡(ωn)

🔹 6. Damped Sinusoidal Signal
x(n)=a^n sin⁡(ωn)

# ALGORITHM:
1.	Start the program
2.	Define the sample index n
3.	Generate each standard discrete-time signal
4.	Plot the signal using stem()
5.	Label the axes and title
6.	Stop the program

# MATLAB CODE:
~~~
clc; 
clear; 
n = -10:10;  % Time index

% Impulse signal 

impulse = (n == 0); 

% Unit Step signal 

unit_step = (n >= 0); 

% Unit Ramp signal 

unit_ramp = n .* (n >= 0); 

% Sinusoidal signal 

sinusoid = sin(0.2 * pi * n); 

% Plotting 

figure; 


subplot(2,2,1); 
stem(n, impulse, 'filled'); 
title('Impulse Signal'); 
xlabel('n'); ylabel('δ[n]'); grid on; 


subplot(2,2,2); 
stem(n, unit_step, 'filled'); 
title('Unit Step Signal'); 
xlabel('n'); ylabel('u[n]'); grid on; 


subplot(2,2,3); 
stem(n, unit_ramp, 'filled'); 
title('Unit Ramp Signal');  
xlabel('n'); ylabel('r[n]'); grid on;  


subplot(2,2,4); 
stem(n, sinusoid, 'filled'); 
title('Sinusoidal Signal'); 
xlabel('n'); ylabel('sin(0.2πn)'); grid on; 

~~~
<img width="751" height="1317" alt="WhatsApp Image 2026-12-18 at 9 27 44 PM" src="https://github.com/user-attachments/assets/982ecc26-add8-4fd8-bfd9-f7ca87ff3168" />
<img width="920" height="1519" alt="WhatsApp Image 2026-12-18 at 9 27 44 PM (1)" src="https://github.com/user-attachments/assets/402b823e-12b2-42fa-b251-8665706161fc" />

# OUTPUT GRAPH:
<img width="870" height="1326" alt="WhatsApp Image 2026-12-18 at 9 27 44 PM (2)" src="https://github.com/user-attachments/assets/d943f2b5-bc19-4e5e-8898-620218eaaa64" />
<img width="785" height="1319" alt="WhatsApp Image 2026-12-18 at 9 27 45 PM" src="https://github.com/user-attachments/assets/1a03922b-c2c4-4411-8bd9-8a272efcbdf3" />


# Result :
Thus, standard discrete-time signals were successfully generated and plotted using MATLAB.



