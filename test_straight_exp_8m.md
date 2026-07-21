---
title: manual_beta/testStraightExp.m

---

# manual_beta/testStraightExp.m



## Functions

|                | Name           |
| -------------- | -------------- |
| | **[figure](Files/test_straight_exp_8m.md#function-figure)**(1 ) |
| [f](Files/triangle_8cpp.md#variable-f) | **[plot](Files/test_straight_exp_8m.md#function-plot)**('[k](Files/triangle_8cpp.md#variable-k)' ) |
| | **[figure](Files/test_straight_exp_8m.md#function-figure)**(2 ) |

## Attributes

|                | Name           |
| -------------- | -------------- |
| [close](Files/structcmd_8h.md#function-close) all clear all clc | **[a](Files/test_straight_exp_8m.md#variable-a)**  |
| | **[t](Files/test_straight_exp_8m.md#variable-t)**  |
| | **[N](Files/test_straight_exp_8m.md#variable-n)**  |
| | **[Ax](Files/test_straight_exp_8m.md#variable-ax)**  |
| | **[Ay](Files/test_straight_exp_8m.md#variable-ay)**  |
| | **[Bx](Files/test_straight_exp_8m.md#variable-bx)**  |
| | **[By](Files/test_straight_exp_8m.md#variable-by)**  |
| | **[Tx](Files/test_straight_exp_8m.md#variable-tx)**  |
| | **[Ty](Files/test_straight_exp_8m.md#variable-ty)**  |
| | **[x](Files/test_straight_exp_8m.md#variable-x)**  |
| | **[y](Files/test_straight_exp_8m.md#variable-y)**  |
| | **[num](Files/test_straight_exp_8m.md#variable-num)**  |
| | **[den](Files/test_straight_exp_8m.md#variable-den)**  |
| | **[f](Files/test_straight_exp_8m.md#variable-f)**  |
| | **[Y](Files/test_straight_exp_8m.md#variable-y)**  |
| | **[den1](Files/test_straight_exp_8m.md#variable-den1)**  |
| | **[f1](Files/test_straight_exp_8m.md#variable-f1)**  |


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

Updated on 2026-07-21 at 19:07:56 +0000
