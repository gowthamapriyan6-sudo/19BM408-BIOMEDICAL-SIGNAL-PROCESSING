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


<img width="928" height="1321" alt="WhatsApp Image 2026-12-18 at 9 49 34 PM" src="https://github.com/user-attachments/assets/c50936aa-e12d-47ed-ace2-57961c4106d9" />

<img width="832" height="1474" alt="WhatsApp Image 2026-12-18 at 9 49 35 PM" src="https://github.com/user-attachments/assets/28332a32-4abe-4e75-925f-f99d149ca46a" />


# OUTPUT GRAPH :


<img width="1056" height="888" alt="WhatsApp Image 2026-12-18 at 9 49 27 PM" src="https://github.com/user-attachments/assets/52852c8d-87b3-4d96-96f4-6002780e66dd" />

# RESULT :
The FIR filter was designed using Hamming window .

