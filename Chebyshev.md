### Cheby 1

<br>

```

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
