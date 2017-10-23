# *Speech Detector of Male to Female using Cepstral Analysis*

This project is for identifying the speaker's gender in the recorded audio file. This utilizes Excel VBA and MATLAB 
as the key tools in the development of the system. The main technique emploted in this project is Cepstral Analysis 
which separate the speech into its source and system components without any a priori knowledge about source and / 
or system (http://iitg.vlab.co.in/?sub=59&brch=164&sim=615&cnt=1)

## Instructions
#### 1. Open MATLAB and run `main.m` file
![](C:\Users\olivo\Desktop)

Matlab will write the signal data to the `CepstrumProject.xlsm` Excel file.
On the Current Folder pane, right-click on `CepstrumPronject.xlsm` and click 'Open Outside MATLAB`

##### In the Excel file
### 2. Click on the Button `Frame Signal` to divide the signal into frames with the following specifications:
Sampling rate: 8KHz
Frame Size: 20ms
Frame Step: 10ms
