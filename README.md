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
<img width="720" height="1280" alt="16412d96-3aa5-4fcf-a51e-75f18da0a85a" src="https://github.com/user-attachments/assets/27b53f38-4516-46eb-b4a3-8a899cd7a42f" />
<img width="720" height="1280" alt="08b1124a-8124-4c4c-b937-077518497169" src="https://github.com/user-attachments/assets/2b9918de-048d-4505-9d04-48355d782ca5" />

# OUTPUT GRAPH :
<img width="720" height="1280" alt="e344d9cf-3fac-4386-8529-653304ffe47b" src="https://github.com/user-attachments/assets/2ca9a9d5-65db-4247-ba10-4d297a191ba7" />
<img width="720" height="1280" alt="5e09627f-c3fe-41bf-b9fc-4d6bcc3a9b23" src="https://github.com/user-attachments/assets/0c96d4b9-7cd2-48d7-bc6a-e6f24573e11d" />

# RESULT :
The FIR filter was designed using Rectangular window.
