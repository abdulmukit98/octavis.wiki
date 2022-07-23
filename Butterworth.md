```

% Design a 10th order band pass (BP) Butterworth filter with a 
% passband from 100 to 200 Hz and plot both impulse response 
% and frequency response


Fs = 1000;   % sampling freq
n = 10;
wn = [100 200] / 500;

[b, a] = butter(n, wn);
figure(1)

% impulse response
[y, t] = impz(b, a, 101);
plot(t, y)
title("Impulse Response");
grid on

% Freq response
figure(2)
freqz(b, a, 512, Fs)
title("Frequency Response") 

% Step response  <<-->> Impulse Response
Fs = 1000;
n = 10;
wn = [100 200]/500;   %  normalized
[b,a] = butter(n, wn);
stepz(b,a)
grid on 

```
