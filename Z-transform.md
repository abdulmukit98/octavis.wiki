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
