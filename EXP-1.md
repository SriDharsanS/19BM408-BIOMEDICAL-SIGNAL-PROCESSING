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
# OUTPUT GRAPH:
<img width="756" height="256" alt="Screenshot 2026-12-18 084553" src="https://github.com/user-attachments/assets/086d4627-3705-467e-8481-a04f658847b4" />

# Result :
Thus, standard discrete-time signals were successfully generated and plotted using MATLAB.



