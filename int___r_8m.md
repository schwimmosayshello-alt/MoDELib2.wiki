---
title: manual_beta/int_R.m

---

# manual_beta/int_R.m



## Functions

|                | Name           |
| -------------- | -------------- |
| | **[latex](Files/int___r_8m.md#function-latex)**(Id ) |

## Attributes

|                | Name           |
| -------------- | -------------- |
| function int_R syms [a](Files/test_straight_exp_8m.md#variable-a)[b](Files/triangle_8cpp.md#variable-b)[c](Files/triangle_8cpp.md#variable-c)[u](Files/triangle_8cpp.md#variable-u) real | **[f](Files/int___r_8m.md#variable-f)**  |
| | **[I](Files/int___r_8m.md#variable-i)**  |
| | **[B](Files/int___r_8m.md#variable-b)**  |
| | **[x](Files/int___r_8m.md#variable-x)**  |
| | **[a](Files/int___r_8m.md#variable-a)**  |
| | **[c](Files/int___r_8m.md#variable-c)**  |
| | **[b](Files/int___r_8m.md#variable-b)**  |


## Functions Documentation

### function latex

```objective-c
latex(
    Id 
)
```



## Attributes Documentation

### variable f

```objective-c
function int_R syms abcu real f =sqrt(a*u^2+b*u+c);
```


### variable I

```objective-c
I =int(f,u)
%Id=simple(subs(I,u,1)-subs(I,u,-1));
```


### variable B

```objective-c
B =rand(3,1);
```


### variable x

```objective-c
x =rand(3,1);
```


### variable a

```objective-c
a =dot(B-A,B-A);
```


### variable c

```objective-c
c =dot(A-x,A-x);
```


### variable b

```objective-c
b =2*dot(A-x,B-A);
```



## Source code

```objective-c
function int_R
%syms a b c u real

%f=sqrt(a*u^2+b*u+c);

%I=int(f,u)
%Id=simple(subs(I,u,1)-subs(I,u,-1));
%latex(Id)

A=rand(3,1);
B=rand(3,1);
x=rand(3,1);

a=dot(B-A,B-A);
c=dot(A-x,A-x);
b=2*dot(A-x,B-A);

4*a*c-b^2
```


-------------------------------

Updated on 2026-07-21 at 19:07:56 +0000
