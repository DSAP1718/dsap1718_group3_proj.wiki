<h1 align="center">
  <br>
  <br>
  <br>
  Speech Detector of Male to Female
  <br>
</h1>

<h4 align="center">by Cepstral Analysis

<p align="center">
<a href="">John Francis T. Olivo</a> · <a href="">Ian Jay Brinosa</a> · <a href="">Ariel S. Conde</a> · <a href="">Shaira Anne Marie P. Rudas</a>
<br>
<a href="">Angelo F. Fiestada</a> · <a href="">Paul Vincent D.L. Sablan</a> · <a href="">Brian Daniel Tiongco</a> 
<br>
</p>
<br>

<h2>How to Use</h2>
<hr>
1. The system starts by initially <strong>recording a continuous signal </strong>using MATLAB for a maximum of five seconds. After recording, the signal is them saved to an excel file.
<br>
a. Open MATLAB <br>
b. Go to project directory <br>
c. Run 'main' to start recording <br> <br>
<img src="https://github.com/DSAP1718/dsap1718_group3_proj/blob/master/Raw/main.PNG">
<br>
<br>
<hr>
2. The signal data, using a 8KHz sampling rate, frame size of 20ms, and frame step of 10ms, undergoes <strong>signal framing</strong>. The result is a signal that is divided into 498 frames, each consisting of 160 samples.
<br>
<img src="https://github.com/DSAP1718/dsap1718_group3_proj/blob/master/Raw/signal.PNG">
<br>
<br>
<hr>
3. After framing, the each frame undergoes the following process: a) zero padding, b) Fast Fourier Transform, c) Power Spectrum, d) Log of Power Spectrum, e) Inverse Fast Fourier Transform, and f) High-Time Liftering, which are essentially the processes in Cepstral Analysis.
<br>
<br>
<img src="https://github.com/DSAP1718/dsap1718_group3_proj/blob/master/Raw/steps.PNG">
<br>
<br>
<hr>
4. <strong>Fast Fourier Analysis </strong>of each frame. The zero padding is done on every frame to turn each
frame into having 256 samples which is a base 2 number (i.e. log base 2 of 256 = 8). This is important in the process of Fast Fourier Transform, specifically a <strong>Radix-2 Decimation in Time (DIT) FFT</strong>
<br>
<br>
<img src="https://github.com/DSAP1718/dsap1718_group3_proj/blob/master/Raw/fft.PNG">
<br>
<br>
<hr>
5. After getting the FFT of each frame, the FFT results are squared to get the <strong>Power Spectrum</strong>
<br>
<br>
<img src="https://github.com/DSAP1718/dsap1718_group3_proj/blob/master/Raw/ps.PNG">
<br>
<br>
<hr>
6. The resulting square outputs are processed to get the <strong>logarithm of power spectrum </strong>
<br>
<br>
<img src="https://github.com/DSAP1718/dsap1718_group3_proj/blob/master/Raw/log.PNG">
<br>
<br>
<hr>
7. The log of the power spectrum then is processed in an <strong>Inverse Fast Fourier Transform. </strong> The results are the <strong>Cepstral Coefficients.</strong>
<br>
<br>
<img src="https://github.com/DSAP1718/dsap1718_group3_proj/blob/master/Raw/ifft.PNG">
<br>
<br>
<hr>
8. The output cepstral coefficients are applied <strong>High-Time Liftering</strong> then mode is applied to the results to identify the gender of the speaker
<br>
<br>
<img src="https://github.com/DSAP1718/dsap1718_group3_proj/blob/master/Raw/lift.PNG">
<br>
<br>
<hr>
8. Sample presentation of the identified gender of the speaker in the input audio
<br>
<br>
<img src="https://github.com/DSAP1718/dsap1718_group3_proj/blob/master/Raw/res.PNG">
<br>
<br>
<hr>
9. Go to the last sheet to view the waveform. Choose a specific frame (i.e. frame 0 - 255) and click button "Waveform"
<br>
<br>
<img src="https://github.com/DSAP1718/dsap1718_group3_proj/blob/master/Raw/WaveformView.PNG">
<br>
<br>
<hr>