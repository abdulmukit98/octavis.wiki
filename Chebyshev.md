### Cheby 1

<br>

```

% Design a 10th order BP Chebyshev filter of type-1 with passband from 
% 100 to 200 Hz and plot the impulse response and frequency response.
% Cosider 25dB ripple in passband

Fs = 1000;
n = 10;
wn = [100 200] / 500;
Rp = 25;     %  Ripples

[b, a] = cheby1(n, Rp, wn);
[y, t] = impz(b, a, 101);         % 101 samples

figure(1)
plot(t, y)
grid on
title("Impulse Response")

figure(2)
freqz(b, a, 512, Fs)    % 512 n-point
title("Frequency Response")f


```
