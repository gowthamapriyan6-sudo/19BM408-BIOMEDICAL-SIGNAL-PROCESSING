# HANNING WINDOW BASED FIR FILTER DESIGN

# AIM:

To design a Low Pass FIR filter using Hanning (Hann) Window and analyze its response.
# THEORY :

Hanning window is defined as:

w(n)=0.5-0.5cos⁡(2πn/N)

Characteristics:

1)Smooth tapering at ends

2)Reduced spectral leakage

3)Moderate stopband attenuation (~31 dB)

4)Wider main lobe than Hamming

Design Equation:

h(n)=h_d (n)⋅w(n)

# ALGORITHM :
1.	Select N and ωc
2.	Compute ideal response
3.	Generate Hanning window
4.	Multiply and obtain FIR coefficients
5.	Plot response

# MATLAB CODE :

<img width="716" height="1600" alt="WhatsApp Image 2026-12-18 at 9 45 13 PM" src="https://github.com/user-attachments/assets/d9027c39-168a-41fd-98b7-9b13cec2e052" />

<img width="814" height="1486" alt="WhatsApp Image 2026-12-18 at 9 45 13 PM (1)" src="https://github.com/user-attachments/assets/b554e76d-641c-4959-9735-41e19267bc6d" />

<img width="837" height="1578" alt="WhatsApp Image 2026-12-18 at 9 45 14 PM" src="https://github.com/user-attachments/assets/ea068c59-3908-4c86-b4d2-3e545433f808" />

# OUTPUT GRAPH :

<img width="720" height="1600" alt="WhatsApp Image 2026-12-18 at 9 44 52 PM" src="https://github.com/user-attachments/assets/5e4979e2-3642-4c10-9f0a-d69d1eba82eb" />

# RESULT :
The FIR filter was designed using Hanning window.
