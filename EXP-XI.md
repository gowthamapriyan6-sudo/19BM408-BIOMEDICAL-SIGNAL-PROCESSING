# Power Spectral Analysis of EEG Signal
# AIM :

To perform spectral analysis of an EEG signal using FFT in MATLAB.

# THEORY :

EEG signals contain multiple frequency components that correspond to different brain activities. Spectral analysis is a technique used to identify the distribution of signal power across different frequency components.
The Fast Fourier Transform (FFT) is an efficient algorithm used to compute the Discrete Fourier Transform (DFT). It converts the signal from the time domain into the frequency domain, allowing us to observe the dominant frequencies present in the EEG signal.
The mathematical expression for the Discrete Fourier Transform is:

X(k)=∑_(n=0)^(N-1)▒〖x(n)〗 e^(-j2πkn/N)

where:
x(n)= input signal
X(k)= frequency spectrum
N= number of samples
Using FFT, the computational complexity is reduced from N² operations to N log₂ N operations, making it suitable for real-time biomedical signal analysis.
Spectral analysis helps in identifying EEG rhythms such as alpha and beta waves, which are important in neurological studies, sleep analysis, and brain-computer interface systems.

# ALGORITHM :
1)Load EEG signal data.
2)Define the sampling frequency.
3)Apply FFT to convert the signal to the frequency domain.    
4)Compute magnitude spectrum.
5) Plot the power spectrum.
6) Identify dominant frequency components.

# MATLAB CODE :

<img width="711" height="1280" alt="WhatsApp Image 2026-12-18 at 10 26 43 PM" src="https://github.com/user-attachments/assets/6421ab4c-197b-4f3e-a01f-33a13da2f5cc" />


# OUTPUT GRAPH :

<img width="567" height="1280" alt="WhatsApp Image 2026-12-18 at 10 26 44 PM" src="https://github.com/user-attachments/assets/3e6b813f-26f5-44cb-b75c-97e3e2fac22c" />



# RESULT :
The EEG signal spectrum was successfully obtained using FFT and frequency components were analyzed.

