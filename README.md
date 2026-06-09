# RADAR-RANGE-EQUATION

# EXP - 8  EVALUATION OF RADAR RANGE USING SCILAB

## AIM:
To calculate the maximum range of a radar system using the Radar Range Equation and verify the results through SCILAB.

---

### Theory:

The Radar Range Equation is a fundamental formula used in radar system design to determine the maximum range at which a radar can detect a target. It is given by:

<img width="292" height="100" alt="image" src="https://github.com/user-attachments/assets/780256d8-a29a-465e-847e-6bf9047252eb" />

<br><br>

<img width="302" height="130" alt="image" src="https://github.com/user-attachments/assets/fe92b7c4-2b9f-48e6-b8c9-e1bbe8b14097" />

---

### Procedure:

1. Set Up the Python Enviroment:Ensure that Pytho is installed on your system. You can use Anaconda for managing Python packages and environments, or any other Python IDE of your choice.
2. Import Necessary Libraries: Import the math library in Python.
3. Define the Radar Range Equation Function: Create a function to calculate the maximum range using the Radar Range Equation.
4. Input Parameters for the Radar System: Define the input parameters such as transmitted power, transmitter gain, receiver gain, radar frequency, radar cross section and minimum detectable power.
5. Calculate the Maximum Range: Use the function to calculate the maximum range of the radar.
6. Execute the program: Run the Python script to calculate and display the maximum range of the radar.

---

### Program:

```
clc;
clear;
close;
Gt = 100;
Gr = 100;
lambda = 0.03;      
sigma = 1;          
R = linspace(1000,100000,1000);
Pt_fixed = 1000;    
Pr = (Pt_fixed*Gt*Gr*lambda^2*sigma)./(((4*%pi)^3)*(R.^4));
Pr_dB = 10*log10(Pr);
Pr_req = 1e-12;
Pt = (Pr_req*((4*%pi)^3)*(R.^4))./(Gt*Gr*lambda^2*sigma);
Pt_dB = 10*log10(Pt);
subplot(2,1,1);
plot(R, Pr_dB);
xlabel("Range (km)");
ylabel("Pr (dBW)");
title("Received Power (Pr) vs Range");
xgrid();
subplot(2,1,2);
plot(R, Pt_dB);
xlabel("Range (km)");
ylabel("Pt (dBW)");
title("Required Transmit Power (Pt) vs Range");
xgrid();
```

### Output Waveform:

### R vs Pr(dB) & R vs Pt(dB)::

<img width="1919" height="1199" alt="image" src="https://github.com/user-attachments/assets/c0e78551-21f4-44bd-ad5e-ee834668aec9" />



### Manual Calculation:

<img width="781" height="1279" alt="image" src="https://github.com/user-attachments/assets/b83f3c59-753c-4839-bea7-f654f19c49b8" />



---

### Result:

Thus, the value of maximum range of a radar of a radar system calculated using the Radar Equation is successfully verified using Scilab.
