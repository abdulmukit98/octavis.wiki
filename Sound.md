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