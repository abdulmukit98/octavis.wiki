
```

% Design a 10th order BP elliptic filter with passband 100 to 200
% Hz. Plot the frequency response and impulse response of the filter
% Consider 5dB ripple in passband and 20dB attenuation in stopband


Fs = 1000;
n = 10;
Rp = 5;
Rs = 20;
wn = [100 200] / 500;  % Fs/2

[b,a] = ellip(n,Rp,Rs,wn);
[y,t] = impz(b,a, 101);
   
figure(1)
plot(t,y)
grid on
title("Impluse Response")

figure(2)
freqz(b,a, 512, Fs)
title("Frequency Response")


```


![plot](https://user-images.githubusercontent.com/56398175/180652389-18347362-ec68-4408-a0a9-5971968802de.jpg)


<br><br><br><br>