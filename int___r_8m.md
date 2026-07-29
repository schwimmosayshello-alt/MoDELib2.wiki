---
title: manual_beta/int_R.m

---

# manual_beta/int_R.m



## Functions

|                | Name           |
| -------------- | -------------- |
| | **[latex](int___r_8m#function-latex)**(Id ) |

## Attributes

|                | Name           |
| -------------- | -------------- |
| function int_R syms [a](test_straight_exp_8m#variable-a)[b](triangle_8cpp#variable-b)[c](triangle_8cpp#variable-c)[u](triangle_8cpp#variable-u) real | **[f](int___r_8m#variable-f)**  |
| | **[I](int___r_8m#variable-i)**  |
| | **[B](int___r_8m#variable-b)**  |
| | **[x](int___r_8m#variable-x)**  |
| | **[a](int___r_8m#variable-a)**  |
| | **[c](int___r_8m#variable-c)**  |
| | **[b](int___r_8m#variable-b)**  |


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

Updated on 2026-07-29 at 15:53:55 +0000
