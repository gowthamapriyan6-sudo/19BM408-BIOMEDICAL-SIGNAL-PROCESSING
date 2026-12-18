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


<img width="716" height="1600" alt="WhatsApp Image 2026-12-18 at 9 45 13 PM" src="https://github.com/user-attachments/assets/58f0a94d-800b-4252-a605-f3225840084a" />


<img width="814" height="1486" alt="WhatsApp Image 2026-12-18 at 9 45 13 PM (1)" src="https://github.com/user-attachments/assets/7ecf4858-cab2-4dd6-8d5f-362d776dcb54" />


<img width="837" height="1578" alt="WhatsApp Image 2026-12-18 at 9 45 14 PM" src="https://github.com/user-attachments/assets/ed283105-4a76-4738-bbdd-e510a5e88803" />

# OUTPUT GRAPH :


<img width="720" height="1600" alt="WhatsApp Image 2026-12-18 at 9 44 52 PM" src="https://github.com/user-attachments/assets/58097d46-142a-41c9-8d6b-2241947bcb7a" />


# RESULT :
The FIR filter was designed using Hamming window .

