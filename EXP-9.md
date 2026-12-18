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

<img width="1056" height="888" alt="WhatsApp Image 2026-12-18 at 9 49 27 PM" src="https://github.com/user-attachments/assets/dc45e61c-e69d-40e2-8dc2-7ea8c68947a7" />


# OUTPUT GRAPH :


<img width="928" height="1321" alt="WhatsApp Image 2026-12-18 at 9 49 34 PM" src="https://github.com/user-attachments/assets/8744ea31-dcc4-425d-b1a1-201e19896e4f" />

<img width="832" height="1474" alt="WhatsApp Image 2026-12-18 at 9 49 35 PM" src="https://github.com/user-attachments/assets/fb031e39-d1c4-4bfb-8741-b02b1f99fb3c" />


# RESULT :
The FIR filter was designed using Hanning window.
