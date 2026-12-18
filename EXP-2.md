# COMPUTATION OF DISCRETE FOURIER TRANSFORM (DFT) OF A DISCRETE-TIME SIGNAL
#  Aim :
To compute and plot the Discrete Fourier Transform (DFT) of a given discrete-time signal using MATLAB.
# Apparatus / Software Required:
•	Computer / Laptop

•	MATLAB software
# Theory :
A discrete-time signal may contain multiple frequency components.
The Discrete Fourier Transform (DFT) converts a signal from the time domain into the frequency domain and shows the strength of each frequency present in the signal.
MATLAB computes DFT efficiently using the Fast Fourier Transform (FFT) algorithm.

Mathematical Expression:
X(k)=∑_(n=0)^(N-1)▒〖x(n)" " 〗 e^(-j2πkn/N)

Where:
	x(n)→ input signal.
  X(k)→ frequency spectrum.
  N→ number of samples.

# Algorithm :
	1) Start the program
	2) Define the discrete-time signal x(n)
	3) Find the length of the signal
	4) Compute the DFT using fft()
	5) Calculate magnitude spectrum using abs()
	6) Plot the DFT using stem()
	7)Stop the program

# MATLAB CODE :
<img width="714" height="1280" alt="WhatsApp Image 2026-12-18 at 9 03 05 PM" src="https://github.com/user-attachments/assets/4e865a59-7bbd-4098-97a0-3119bf4050a9" />
<img width="691" height="1280" alt="WhatsApp Image 2026-12-18 at 9 03 05 PM (1)" src="https://github.com/user-attachments/assets/fec99f34-4e33-49c4-a230-d829cb183c8b" />

# OUTPUT GRAPH :
<img width="720" height="1280" alt="WhatsApp Image 2026-12-18 at 9 03 04 PM" src="https://github.com/user-attachments/assets/848dd8e3-15e9-4e84-9aa2-99607dbd9617" />
<img width="702" height="1250" alt="WhatsApp Image 2026-12-18 at 9 03 05 PM (2)" src="https://github.com/user-attachments/assets/135ca25b-d6e1-4527-978c-2fb03c4c2938" />

# Result :
Thus, the Discrete Fourier Transform of the given discrete-time signal was successfully computed and plotted using MATLAB.



