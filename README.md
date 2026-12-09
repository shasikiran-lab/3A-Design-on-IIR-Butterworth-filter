# IIR-FILTER-DESIGN
# EXP 3 A: DESIGN OF LOW PASS BUTTERWORTH FILTER USING BILINEAR TRANSFORMATION TECHNIQUE

# AIM: 

# To perform design of Butterworth Filter Using Impulse Invariant and Bilinear Transformation Techniques using SCILAB.

# APPARATUS REQUIRED: 
PC installed with SCILAB. 

# PROGRAM: 
clc;
clear;
clf;

wp = input("Enter the pass band frequency (Radians )= ");
ws = input("Enter the stop band frequency (Radians )= ");
ap = input("Enter the pass band attenuation (dB)= ");
as = input("Enter the stop band attenuation (dB)= ");
T  = input("Enter the Value of sampling Time= ");

omegap = (2 / T) * tan(wp / 2);
omegas = (2 / T) * tan(ws / 2);
disp(omegap, "omegap=");
disp(omegas, "omegas=");

num_N = log10((10^(0.1 * as) - 1) / (10^(0.1 * ap) - 1));
den_N = 2 * log10(omegas / omegap);
N = ceil(num_N / den_N);
disp(N, "N=", "Round off value of N=");

omegac = omegap / ((10^(0.1 * ap) - 1)^(1 / (2 * N)));
disp(omegac, "omegac=");

[pols, gn] = zpbutt(N, 1);
s = poly(0, 's');
Hs_norm = gn / real(poly(pols, 's'));
disp(Hs_norm, "Normalised Analog LPF Transfer function H(S)=");

Hs = horner(Hs_norm, s / omegac);
disp(Hs, "Analog LPF Transfer function H(S)=");

z = poly(0, 'z');
Hz = horner(Hs, (2 / T) * ((z - 1) / (z + 1)));
disp(Hz, "Digital LPF Transfer function H(Z)=");

[Hw, w] = frmag(Hz, 512);
plot(2 * w, abs(Hw));
xgrid();
xtitle("Frequency Response of Butterworth IIR LPF", "Normalized Digital Frequency w", "Magnitude");

# CALCULATIONS:
<img width="811" height="1280" alt="image" src="https://github.com/user-attachments/assets/af0c872f-1a1f-4d97-a822-8753f7f53bee" />
<img width="720" height="1280" alt="image" src="https://github.com/user-attachments/assets/c8675e4b-41b0-43be-af90-987866187b97" />
<img width="835" height="1280" alt="image" src="https://github.com/user-attachments/assets/eefdf5d1-4160-4c30-a877-d3f2c4ff1ab5" />




# OUTPUT: 
<img width="1122" height="656" alt="{B6CFA5A2-7123-44C6-8813-A35F7BC3ECD4}" src="https://github.com/user-attachments/assets/e801b8de-d1be-483b-b5b9-a358b4eeaf3c" />



# RESULT: 

Thus, design of Butterworth Low pass IIR filter waveforms were plotted and output was verified.

