# DIT–FAST FOURIER TRANSFORM (FFT) USING RADIX-2 ALGORITHM
# AIM:
To compute the Fast Fourier Transform (FFT) of a discrete-time signal using the Radix-2 Decimation-in-Time (DIT) algorithm using MATLAB.

# APPARATUS REQUIRED :
•	Computer / Laptop

•	MATLAB software

# Theory :
The Fast Fourier Transform (FFT) is a fast method of computing the Discrete Fourier Transform (DFT).
In the Radix-2 Decimation-in-Time (DIT) FFT:
	The input signal is divided first (decimated in time)
	The signal is split into even and odd indexed samples
	Smaller DFTs are computed
	Results are combined using butterfly operations
The Radix-2 DIT FFT requires the number of samples to be a power of 2:

N=2^m

This method reduces the computational complexity from:

DFT: N^2

FFT: N〖log⁡〗_2 N

Key Features of DIT-FFT :  
1) Decimation is done in time domain .

2) Input sequence is bit-reversed .
  
3) Output is in natural order  .
  
4) FFT is computed in log₂N stages.

# Algorithm :
1)Start the program

2)Define a discrete-time signal of length N=2^m

3)Rearrange the input in bit-reversed order

4)Apply FFT using Radix-2 DIT method

5)Compute the magnitude spectrum

6)Plot the FFT output

7)Stop the program

# MATLAB CODE:

<img width="704" height="1302" alt="WhatsApp Image 2026-12-18 at 9 17 22 PM" src="https://github.com/user-attachments/assets/8465a428-ac54-4a0b-9115-832abfff3507" />


<img width="892" height="1599" alt="WhatsApp Image 2026-12-18 at 9 17 30 PM" src="https://github.com/user-attachments/assets/f2b9ef4a-0d41-45b5-aceb-6bd263eb0d9d" />

# OUTPUT GRAPH :

<img width="720" height="1600" alt="WhatsApp Image 2026-12-18 at 9 17 31 PM" src="https://github.com/user-attachments/assets/abbd4e10-4efa-4d3c-bc35-af1c31abda66" />

<img width="720" height="1600" alt="WhatsApp Image 2026-12-18 at 9 17 32 PM" src="https://github.com/user-attachments/assets/86de39f5-239b-497d-9a48-0a931e88c3a4" />


# RESULT:
Thus, the Fast Fourier Transform of the given discrete-time signal was successfully computed using the Radix-2 Decimation-in-Time (DIT) FFT algorithm in MATLAB.


