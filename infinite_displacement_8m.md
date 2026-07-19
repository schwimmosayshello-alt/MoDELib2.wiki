---
title: manual_beta/infiniteDisplacement.m

---

# manual_beta/infiniteDisplacement.m



## Functions

|                | Name           |
| -------------- | -------------- |
| virtual id | **[z](Files/infinite_displacement_8m.md#function-z)**() |
| the R | **[vector](Files/infinite_displacement_8m.md#function-vector)**(source to field) |
| | **[disp](Files/infinite_displacement_8m.md#function-disp)**('Done integration' ) |

## Attributes

|                | Name           |
| -------------- | -------------- |
| function infiniteDisplacement syms [Ax](Files/test_straight_exp_8m.md#variable-ax)[Ay](Files/test_straight_exp_8m.md#variable-ay) Az [Bx](Files/test_straight_exp_8m.md#variable-bx)[By](Files/test_straight_exp_8m.md#variable-by) Bz qx qy qz [u](Files/triangle_8cpp.md#variable-u) L [x](Files/triangle_8cpp.md#variable-x)[y](Files/triangle_8cpp.md#variable-y)[z](Files/infinite_displacement_8m.md#function-z) real | **[A](Files/infinite_displacement_8m.md#variable-a)**  |
| initial point of the source segment | **[B](Files/infinite_displacement_8m.md#variable-b)**  |
| final point of the source segment | **[t](Files/infinite_displacement_8m.md#variable-t)**  |
| the tangent [vector](Files/infinite_displacement_8m.md#function-vector) | **[S](Files/infinite_displacement_8m.md#variable-s)**  |
| the field point | **[Rv](Files/infinite_displacement_8m.md#variable-rv)**  |
| the magnitude of the R [vector](Files/infinite_displacement_8m.md#function-vector) | **[q](Files/infinite_displacement_8m.md#variable-q)**  |
| The [q](Files/infinite_displacement_8m.md#variable-q)[vector](Files/infinite_displacement_8m.md#function-vector) | **[I](Files/infinite_displacement_8m.md#variable-i)**  |


## Functions Documentation

### function z

```objective-c
virtual id z()
```


### function vector

```objective-c
the R vector(
    source to field
)
```


### function disp

```objective-c
disp(
    'Done integration' 
)
```



## Attributes Documentation

### variable A

```objective-c
function infiniteDisplacement syms AxAy Az BxBy Bz qx qy qz u L xyz real A =[AxAy Az]';
```


### variable B

```objective-c
initial point of the source segment B =[BxBy Bz]';
```


### variable t

```objective-c
final point of the source segment t =(B-A)/L;
```


### variable S

```objective-c
the tangent vector S =A*(1-u)+B*u;
```


### variable Rv

```objective-c
the field point Rv =X-S;
```


### variable q

```objective-c
the magnitude of the R vector q =[qx qy qz]';
```


### variable I

```objective-c
The qvector I =int(dot(t,cross(q,Rv))/(R*(R-dot(q,Rv))),u,0,1);
```



## Source code

```objective-c
%function infiniteDisplacement
syms Ax Ay Az Bx By Bz qx qy qz u L x y z real

A=[Ax Ay Az]';        % initial point of the source segment
B=[Bx By Bz]';        % final point of the source segment
t=(B-A)/L;            % the tangent vector
S=A*(1-u)+B*u;        % the source point moving along A->B as a function of u in [0,1]
X=[x y z]';           % the field point
Rv=X-S;               % the R vector (source to field)
R=sqrt(dot(Rv,Rv));   % the magnitude of the R vector
q=[qx qy qz]';        % The q vector


%I=int(dot(t,cross(q,Rv))/(R*(R-dot(q,Rv))),u,0,1);
I=int(Rv/dot(Rv,Rv));
disp('Done integration')
Is=simple(I);
Is
```


-------------------------------

Updated on 2026-07-19 at 19:11:59 +0000
