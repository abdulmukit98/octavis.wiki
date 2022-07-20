```

    %  Z-transform of x(n) = kn   and  x(n) = cos(kn)
    syms k n
    ztrans(k*n)

    syms k n
    ztrans(cos(k*n))


       % ztrans of 2^n U(n) and ROC
       syms n
       ztrans(2^n)

       % ROC
       [z, p, k] = tf2zp([1 0], [1 -2])
       zplane(z, p);


% Inverse Z-trans
syms z n
iztrans(z/(z-2))

```

<br><br>
### Z_trans  Inverse_Z
![image](https://user-images.githubusercontent.com/56398175/179925998-8b1597d3-ebbb-48de-a136-a8f6bca04bb4.png)

```
% 10 terms
n = 0 : 9;
%%  U(n-2)  Unit step delayed signal
u2 = [0 0 1 1 1 1 1 1 1 1];

%% LHS
xn = (n-2) .*  ((0.5) .^ (n-2))  .* cos( (pi/3)*(n-2) )   .* u2


RHS
b = [0  0    0    0.25  -0.5    0.0625 ];
a = [1 -1  0.75  -0.25  0.0625   ];
z = filter(b, a, [1 0 0 0 0 0 0 0 0 0])
```

<br><br>
### pole / zero

```

    zero = [1+2j; -j]
    pole = [1; 1-j; 5+5j]
    zplane(zero, pole);
    title("Pole/Zero Plot")


```

