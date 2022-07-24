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
![plot](https://user-images.githubusercontent.com/56398175/180635535-9d8c23b9-4b40-48b2-a837-c005fd3ff2aa.jpg)
![plot](https://user-images.githubusercontent.com/56398175/180635551-98c4a466-8873-4e55-b06e-428909ecb563.jpg)

<br><br><br><br>

### Type-2

<br>

```

% type-2  Stopband ripple
Fs = 1000;
n = 10;
wn = [100 200] / 500;
Rp = 25;

[b,a] = cheby1(n, Rp, wn, 'Stop');
[y,t] = impz(b, a, 101);
figure(1)
plot(t,y)
grid on
title("Impulse Response")

figure(2)
freqz(b, a, 512, Fs)
title("Frequency Response")


```
![plot](https://user-images.githubusercontent.com/56398175/180635683-95a80117-adce-4852-8da7-c4af03a90b80.jpg)
![plot](https://user-images.githubusercontent.com/56398175/180635696-c549f2fb-d4c8-461e-b70b-d304a856f4b7.jpg)

<br><br><br><br>



