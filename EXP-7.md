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


<img width="888" height="1571" alt="WhatsApp Image 2026-12-18 at 9 39 28 PM (1)" src="https://github.com/user-attachments/assets/1470495c-d00c-4e9c-8116-76766d20a257" />


<img width="720" height="1600" alt="WhatsApp Image 2026-12-18 at 9 39 29 PM" src="https://github.com/user-attachments/assets/06fbbc97-133f-431e-8c29-63cde89cf496" />

# OUTPUT GRAPH :


<img width="788" height="1557" alt="WhatsApp Image 2026-12-18 at 9 39 28 PM" src="https://github.com/user-attachments/assets/342b6884-9d16-4fba-9638-b8e6bd3b5cc9" />



# RESULT :
The FIR filter was designed using Rectangular window.
