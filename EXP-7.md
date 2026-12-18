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

<img width="794" height="1363" alt="WhatsApp Image 2026-12-18 at 9 30 40 PM" src="https://github.com/user-attachments/assets/9b59da65-092a-489b-a599-36dc4afd9f9b" />

<img width="803" height="1400" alt="WhatsApp Image 2026-12-18 at 9 30 46 PM" src="https://github.com/user-attachments/assets/a7f43dab-9c7c-42be-80f4-d59f7583ffc1" />

# OUTPUT GRAPH :

<img width="844" height="1578" alt="WhatsApp Image 2026-12-18 at 9 30 36 PM" src="https://github.com/user-attachments/assets/316f3080-94d9-4930-b9de-e99a0d05cf73" />

# RESULT :
The FIR filter was designed using Rectangular window.
