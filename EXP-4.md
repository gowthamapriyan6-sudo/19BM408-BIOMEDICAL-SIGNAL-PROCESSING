# DIF–FAST FOURIER TRANSFORM (FFT) USING RADIX-2 ALGORITHM
 
# Aim :
To compute the Fast Fourier Transform (FFT) of a discrete-time signal using the Radix-2 Decimation-in-Frequency (DIF) algorithm using MATLAB.
  
# Apparatus / Software Required :
Computer / Laptop

MATLAB software

# Theory :
The Fast Fourier Transform (FFT) is an efficient algorithm used to compute the Discrete Fourier Transform (DFT).
In the Radix-2 Decimation-in-Frequency (DIF) FFT:
	The frequency components are split first
	The input signal is combined initially
	Decimation happens in the frequency domain
	Butterfly operations start with larger blocks and proceed to smaller blocks
The Radix-2 DIF FFT requires the signal length to be a power of 2:

N=2^m

Key Difference from DIT:

DIT → decimation in time, bit-reversed input
  
DIF → decimation in frequency, bit-reversed output

 Key Features of DIF-FFT:
 
Decimation is done in frequency domain

Input is in natural order

Output is in bit-reversed order

FFT computation is done in log₂N stages

Twiddle factors are applied after subtraction

#  Algorithm :
1)Start the program

2)Define a discrete-time signal with length N=2^m

3)Perform FFT using Radix-2 DIF method

4)Compute the magnitude spectrum

5)Plot the FFT output

6)Stop the program

# MATLAB CODE :
<img width="704" height="1302" alt="WhatsApp Image 2026-12-18 at 9 17 22 PM" src="https://github.com/user-attachments/assets/3058615f-85ad-4f46-94ce-ed86c984a214" />
<img width="892" height="1599" alt="WhatsApp Image 2026-12-18 at 9 17 30 PM" src="https://github.com/user-attachments/assets/61cf6494-a2ac-41d2-8ffe-ef1fcfd3b773" />


# OUTPUT GRAPH :
<img width="720" height="1600" alt="WhatsApp Image 2026-12-18 at 9 17 31 PM" src="https://github.com/user-attachments/assets/7db84b50-38f5-41c1-a87f-0f6c4feaf594" />
<img width="720" height="1600" alt="WhatsApp Image 2026-12-18 at 9 17 32 PM" src="https://github.com/user-attachments/assets/5da5f50a-856d-4102-82ea-1521e33f9dc2" />

# RESULT :
Thus, the Fast Fourier Transform of the given discrete-time signal was successfully computed using the Radix-2 Decimation-in-Frequency (DIF) FFT algorithm in MATLAB.

