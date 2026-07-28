---
title: manual_beta/testStraightExp.m

---

# manual_beta/testStraightExp.m



## Functions

|                | Name           |
| -------------- | -------------- |
| | **[figure](test_straight_exp_8m#function-figure)**(1 ) |
| [f](triangle_8cpp#variable-f) | **[plot](test_straight_exp_8m#function-plot)**('[k](triangle_8cpp#variable-k)' ) |
| | **[figure](test_straight_exp_8m#function-figure)**(2 ) |

## Attributes

|                | Name           |
| -------------- | -------------- |
| [close](structcmd_8h#function-close) all clear all clc | **[a](test_straight_exp_8m#variable-a)**  |
| | **[t](test_straight_exp_8m#variable-t)**  |
| | **[N](test_straight_exp_8m#variable-n)**  |
| | **[Ax](test_straight_exp_8m#variable-ax)**  |
| | **[Ay](test_straight_exp_8m#variable-ay)**  |
| | **[Bx](test_straight_exp_8m#variable-bx)**  |
| | **[By](test_straight_exp_8m#variable-by)**  |
| | **[Tx](test_straight_exp_8m#variable-tx)**  |
| | **[Ty](test_straight_exp_8m#variable-ty)**  |
| | **[x](test_straight_exp_8m#variable-x)**  |
| | **[y](test_straight_exp_8m#variable-y)**  |
| | **[num](test_straight_exp_8m#variable-num)**  |
| | **[den](test_straight_exp_8m#variable-den)**  |
| | **[f](test_straight_exp_8m#variable-f)**  |
| | **[Y](test_straight_exp_8m#variable-y)**  |
| | **[den1](test_straight_exp_8m#variable-den1)**  |
| | **[f1](test_straight_exp_8m#variable-f1)**  |


## Functions Documentation

### function figure

```objective-c
figure(
    1 
)
```


### function plot

```objective-c
f plot(
    'k' 
)
```


### function figure

```objective-c
figure(
    2 
)
```



## Attributes Documentation

### variable a

```objective-c
close all clear all clc a =rand(2,1)
b=rand(2,1);
```


### variable t

```objective-c
t =(b-a)/norm(b-a);
```


### variable N

```objective-c
N =50;
```


### variable Ax

```objective-c
Ax =ones(N,N)*a(1);
```


### variable Ay

```objective-c
Ay =ones(N,N)*a(2);
```


### variable Bx

```objective-c
Bx =ones(N,N)*b(1);
```


### variable By

```objective-c
By =ones(N,N)*b(2);
```


### variable Tx

```objective-c
Tx =ones(N,N)*t(1);
```


### variable Ty

```objective-c
Ty =ones(N,N)*t(2);
```


### variable x

```objective-c
x =[0:N-1]/(N-1);
```


### variable y

```objective-c
y =[0:N-1]/(N-1);
```


### variable num

```objective-c
num =(Bx-X).*Tx+(By-Y).*Ty+sqrt((Bx-X).^2+(By-Y).^2);
```


### variable den

```objective-c
den =(Ax-X).*Tx+(Ay-Y).*Ty+sqrt((Ax-X).^2+(Ay-Y).^2);
```


### variable f

```objective-c
f =log(num./den);
```


### variable Y

```objective-c
Y;
```


### variable den1

```objective-c
den1 =-(Bx-X).*Tx-(By-Y).*Ty+sqrt((Bx-X).^2+(By-Y).^2);
```


### variable f1

```objective-c
f1 =log(num1./den1);
```



## Source code

```objective-c
close all
clear all
clc

a=rand(2,1)
b=rand(2,1);
t=(b-a)/norm(b-a);

N=50;
Ax=ones(N,N)*a(1);
Ay=ones(N,N)*a(2);
Bx=ones(N,N)*b(1);
By=ones(N,N)*b(2);
Tx=ones(N,N)*t(1);
Ty=ones(N,N)*t(2);

x=[0:N-1]/(N-1);
y=[0:N-1]/(N-1);
[X,Y]=meshgrid(x,y);

num=(Bx-X).*Tx+(By-Y).*Ty+sqrt((Bx-X).^2+(By-Y).^2);
den=(Ax-X).*Tx+(Ay-Y).*Ty+sqrt((Ax-X).^2+(Ay-Y).^2);
f=log(num./den);

figure(1)
clf
hold on
pcolor(X,Y,f)
plot([a(1) b(1)],[a(2) b(2)],'k')
axis equal

num1=-(Ax-X).*Tx-(Ay-Y).*Ty+sqrt((Ax-X).^2+(Ay-Y).^2);
den1=-(Bx-X).*Tx-(By-Y).*Ty+sqrt((Bx-X).^2+(By-Y).^2);
f1=log(num1./den1);

figure(2)
clf
hold on
pcolor(X,Y,f1)
plot([a(1) b(1)],[a(2) b(2)],'k')
axis equal

% figure(3)
% clf
% hold on
% surf(X,Y,f-f1)
% plot([a(1) b(1)],[a(2) b(2)],'k')
% axis equal
```


-------------------------------

Updated on 2026-07-28 at 15:18:37 +0000
