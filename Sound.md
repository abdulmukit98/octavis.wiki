### ones

```
    ones(M , 1)     //  M rows  1 colm


% Speech signal with noise rimoval

load handel
u = y(1 : 20000);
sound(u)

d = 0.5 * rand(length(u), 1) - 0.5;  % white noise
x = u + d;  % noisy signal
sound(x)

M = 5;
b = ones(M,1)/M;
z = 2 * filter(b, 1, x);
sound(z)

subplot(3, 1, 1)
plot(u)
subplot(3,1,2)
plot(x)
subplot(3,1,3)
plot(z)
```


### specgram

```
% Speech signal Moving avarage filter noise remov

load handel
u = y(1 : 16000);
%sound(u)

[num, den] = ellip(4, 3, 40, 0.75, 'high');

noise = filter(num, den, randn(length(u), 1) );    %% white noise
x = u + noise;   %% noisy signal
%sound(x)

x = x/max( max(x) );    %% normalized 
%sound(x)

M = 5; 
b = ones(M,1) / M;
z = 2 * filter(b, 1, x)
%sound(z)
figure(1)
subplot(1, 3, 1)
specgram(u, [], Fs)
title("Original Wave")
subplot(1, 3, 2)
specgram(x, [], Fs)
title("Noisy wave")
subplot(1,3,3)
specgram(z, [], Fs)
title("Filtered Wave")

figure(2)
subplot(3,1,1)
plot(u)
title("original wave")

subplot(3,1,2)
plot(x)
title("Noisy signal")

subplot(3,1,3)
plot(z)
title("Filtered Wave")

sound(u, Fs);
sound(x, Fs);
sound(z, Fs);

```
