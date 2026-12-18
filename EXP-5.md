# DESIGN OF DIGITAL BUTTERWORTH LOW PASS FILTER USING BILINEAR TRANSFORMATION
# Aim:

To design a digital Butterworth low pass filter using the bilinear transformation method in MATLAB satisfying the given constraints:

0.707≤∣H(ω)∣≤1.0;0≤ω≤0.2π

∣H(ω)∣≤0.08;0.4π≤ω≤π

Assume sampling period T=1second.

# APPARATUS REQUIRED :
MATLAB software
Computer system

Given Specifications

Passband edge frequency:

ω_p=0.2π

Stopband edge frequency:

ω_s=0.4π

Passband ripple:

A_p=-20〖log⁡〗_10 (0.707)=3" dB"

Stopband attenuation:

A_s=-20〖log⁡〗_10 (0.08)≈21.94" dB"

Sampling period:

T=1" second"

# THEORY :
The Butterworth filter is a maximally flat magnitude filter with no ripples in the passband and stopband.
The bilinear transformation converts an analog filter into a digital filter using the relation:

s=2/T  (1-z^(-1))/(1+z^(-1) )

Frequency pre-warping is done to compensate for frequency distortion introduced by bilinear transformation.
The steps involved are:

1)Prewarp digital frequencies to analog frequencies.  

2)Design analog Butterworth filter.
  
3)Convert analog filter into digital filter using bilinear transformation.
  
4)Plot magnitude and phase response.

# ALGORITHM :

1.	Specify passband and stopband edge frequencies.
2.	Convert digital frequencies to analog frequencies using pre-warping.
3.	Compute filter order and cutoff frequency using Butterworth approximation.
4.	Design analog Butterworth low pass filter.
5.	Convert analog filter into digital filter using bilinear transformation.
6.	Plot frequency response using freqz.
7.	Verify whether the filter satisfies the given constraints.

# MATLAB CODE :
<img width="726" height="1600" alt="WhatsApp Image 2026-12-18 at 9 24 53 PM (1)" src="https://github.com/user-attachments/assets/90df986c-6ec6-4420-beb3-e8b90334c391" />
<img width="761" height="1358" alt="WhatsApp Image 2026-12-18 at 9 24 53 PM" src="https://github.com/user-attachments/assets/85efe72f-18e1-4dce-84f2-8c8c38010583" />
<img width="793" height="1482" alt="WhatsApp Image 2026-12-18 at 9 24 54 PM" src="https://github.com/user-attachments/assets/b5d996db-28c3-421d-82af-1f021e143f11" />

# OUTPUT GRAPH :
<img width="796" height="1600" alt="WhatsApp Image 2026-12-18 at 9 24 46 PM" src="https://github.com/user-attachments/assets/8f31c02d-5a9f-4bc2-82f2-f1bec74ce0d3" />
<img width="747" height="1600" alt="WhatsApp Image 2026-12-18 at 9 24 47 PM" src="https://github.com/user-attachments/assets/65f81d84-cbf5-41ca-bce9-c59a982da116" />
<img width="692" height="1600" alt="WhatsApp Image 2026-12-18 at 9 24 52 PM" src="https://github.com/user-attachments/assets/df2abcdd-3d73-48c1-8529-dd8f11ed8582" />

# RESULT:
A digital Butterworth low pass filter satisfying the given constraints was successfully designed using the bilinear transformation method and its frequency response was verified using MATLAB.



