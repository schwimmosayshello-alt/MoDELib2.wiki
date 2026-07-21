---
title: examples/templ.cpp

---

# examples/templ.cpp



## Classes

|                | Name           |
| -------------- | -------------- |
| class | **[Test](Classes/class_test.md)** <br>This is a test class.  |
| class | **[Test< void *, 200 >](Classes/class_test_3_01void_01_5_00_01200_01_4.md)**  |
| class | **[Test< T * >](Classes/class_test_3_01_t_01_5_01_4.md)**  |




## Source code

```cpp

template<class T,int i=100> class Test
{
  public:
    Test();
    Test(const Test &);
};

template<> class Test<void *,200>
{
  public:
    Test();
};

template<class T> class Test<T *> : public Test<void *,200>
{
  public:
    Test();
};

template<class T,int i> Test<T,i>::Test() {}

template<class T,int i> Test<T,i>::Test(const Test &t) {}

template<class T> Test<T *>::Test() {}

template<> Test<void *,200>::Test() {}
```


-------------------------------

Updated on 2026-07-21 at 19:07:56 +0000
