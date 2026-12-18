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


<img width="794" height="1429" alt="WhatsApp Image 2026-12-18 at 9 36 07 PM" src="https://github.com/user-attachments/assets/2da52700-55bd-44a3-8c53-bafb8adfa700" />

<img width="772" height="1431" alt="WhatsApp Image 2026-12-18 at 9 36 08 PM" src="https://github.com/user-attachments/assets/b8896414-15d4-497c-b270-1ae141a206d1" />

# OUTPUT GRAPH :


<img width="748" height="1518" alt="WhatsApp Image 2026-12-18 at 9 36 03 PM" src="https://github.com/user-attachments/assets/5fb65cef-a292-47c2-85e5-790e931831cc" />


# RESULT :
The FIR filter was designed using Rectangular window.
