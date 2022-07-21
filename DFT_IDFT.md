```

n = 0 : 1 : 7;
Ts = 1 / 8000;

xn = sin(2*pi*1000*n*Ts) + 0.5*sin(2*pi*2000*n*Ts + 3*pi/4);
xn'

X = fft(xn);
X'
Y = ifft(X);
Y'

D = dftmtx(4)


```


```

x = [1 0 0 1];
y = fft(x)
subplot(2, 1, 1)
stem(abs(y), 'k')
xlabel('m')
ylabel('X(m)')
title("Absolute value of DFT seq")
grid on

subplot(2,1,2)
stem(angle(y), '-')
xlabel('m')
ylabel("Angle(X(m))")
title("Angle of DFT seq")
grid on

```


<br><br>

### DFT on a rectangular pulse

```
 
fs = 500;
t = -1 : 1/fs : 1;
x = rectpuls(t, 0.12)
subplot(2,2,1)
plot(t, x)
grid on

y = fft(x)
y = fftshift(y)
subplot(2,2,2)
plot(abs(y))
grid on


x = rectpuls(t, 0.02);
subplot(2,2,3)
plot(t, x)
grid on

y = fft(x)
y = fftshift(y)
subplot(2,2,4)
plot(abs(y))
grid on

```
