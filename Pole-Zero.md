![image](https://user-images.githubusercontent.com/56398175/180652538-1b4e65ee-655d-499e-b131-af3e44f72edb.png)

```

pzmap( [1 0 -1], [1 0 0.877])
b = [1 0 -1];
a = [1 0 .877];
Fs = 500;

freqz(b, a, 512, Fs)


```
![plot](https://user-images.githubusercontent.com/56398175/180653264-17e24ae1-35d3-4a8c-a0cc-66ecbe0afbdd.jpg)
![plot](https://user-images.githubusercontent.com/56398175/180653286-f6c036f2-8ca9-4f97-843c-b913eb812f9d.jpg)

<br><br><br><br>


### Notch Filter

![image](https://user-images.githubusercontent.com/56398175/180653400-41dfdb4c-a81d-45ba-8d9c-3e20c0e4fde3.png)


```

% Question 5 Notch Filter

b = [1, 0, 1];
a = [1, 0, -.877];    % negetive Demominator
fs = 500;
freqz(b,a,512,fs)


```

Band Reject Filter
![plot](https://user-images.githubusercontent.com/56398175/180653638-b46866a5-fb74-4e7f-8733-5ff7b479aa96.jpg)

<br><br><br><br>
