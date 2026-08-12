---
title: manual_beta/infiniteDisplacement.m

---

# manual_beta/infiniteDisplacement.m



## Functions

|                | Name           |
| -------------- | -------------- |
| virtual id | **[z](infinite_displacement_8m#function-z)**() |
| the R | **[vector](infinite_displacement_8m#function-vector)**(source to field) |
| | **[disp](infinite_displacement_8m#function-disp)**('Done integration' ) |

## Attributes

|                | Name           |
| -------------- | -------------- |
| function infiniteDisplacement syms [Ax](test_straight_exp_8m#variable-ax)[Ay](test_straight_exp_8m#variable-ay) Az [Bx](test_straight_exp_8m#variable-bx)[By](test_straight_exp_8m#variable-by) Bz qx qy qz [u](triangle_8cpp#variable-u) L [x](triangle_8cpp#variable-x)[y](triangle_8cpp#variable-y)[z](infinite_displacement_8m#function-z) real | **[A](infinite_displacement_8m#variable-a)**  |
| initial point of the source segment | **[B](infinite_displacement_8m#variable-b)**  |
| final point of the source segment | **[t](infinite_displacement_8m#variable-t)**  |
| the tangent [vector](infinite_displacement_8m#function-vector) | **[S](infinite_displacement_8m#variable-s)**  |
| the field point | **[Rv](infinite_displacement_8m#variable-rv)**  |
| the magnitude of the R [vector](infinite_displacement_8m#function-vector) | **[q](infinite_displacement_8m#variable-q)**  |
| The [q](infinite_displacement_8m#variable-q)[vector](infinite_displacement_8m#function-vector) | **[I](infinite_displacement_8m#variable-i)**  |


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

Updated on 2026-08-12 at 15:47:54 +0000
