# HAMMING WINDOW BASED FIR FILTER DESIGN
# AIM :
To design a Low Pass FIR filter using Hamming Window and study its frequency characteristics.
# THEORY:

Hamming window is defined as:

w(n)=0.54-0.46cos⁡(2πn/N)

Characteristics:
Reduced side lobes

Better stopband attenuation (~41 dB)

Slightly wider main lobe than rectangular

Reduced ripple

Design Equation:

h(n)=h_d (n)⋅w(n)

Where hd(n) is ideal impulse response.

# ALGORITHM:
1.	Choose N and ωc
2.	Compute ideal impulse response
3.	Generate Hamming window
4.	Multiply and obtain h(n)
5.	Plot magnitude & phase

# MATLAB CODE :

<img width="888" height="1571" alt="WhatsApp Image 2026-12-18 at 9 39 28 PM (1)" src="https://github.com/user-attachments/assets/c569d9b2-7778-445a-9a2f-09d3973a5235" />

<img width="720" height="1600" alt="WhatsApp Image 2026-12-18 at 9 39 29 PM" src="https://github.com/user-attachments/assets/0ed93ed3-cfe9-4e87-ae76-610a08e6ae0e" />

# OUTPUT GRAPH :

<img width="788" height="1557" alt="WhatsApp Image 2026-12-18 at 9 39 28 PM" src="https://github.com/user-attachments/assets/ebe16d20-4602-4886-905d-47d9183d82d7" />

# RESULT :
The FIR filter was designed using Hamming window .

