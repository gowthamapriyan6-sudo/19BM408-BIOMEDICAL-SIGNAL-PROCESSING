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

<img width="1336" height="1600" alt="WhatsApp Image 2026-12-18 at 9 54 07 PM" src="https://github.com/user-attachments/assets/cca5c2a4-c8c2-4e25-a2b1-c41558359c8b" />

<img width="942" height="1547" alt="WhatsApp Image 2026-12-18 at 9 54 07 PM (1)" src="https://github.com/user-attachments/assets/53355b8a-9391-47f1-9f90-bb4133f20675" />

# OUTPUT GRAPH :

<img width="920" height="1598" alt="WhatsApp Image 2026-12-18 at 9 54 06 PM" src="https://github.com/user-attachments/assets/64650f6a-45ca-4661-8048-43f324b0266a" />

# RESULT :
The EEG signal spectrum was successfully obtained using FFT and frequency components were analyzed.

