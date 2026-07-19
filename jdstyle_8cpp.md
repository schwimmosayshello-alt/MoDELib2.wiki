---
title: examples/jdstyle.cpp

---

# examples/jdstyle.cpp



## Classes

|                | Name           |
| -------------- | -------------- |
| class | **[Javadoc_Test](Classes/class_javadoc___test.md)**  |




## Source code

```cpp

class Javadoc_Test
{
  public:

    enum TEnum { 
          TVal1, 
          TVal2, 
          TVal3  
         } 
       *enumPtr, 
       enumVar;  
      Javadoc_Test();

     ~Javadoc_Test();
    
       int testMe(int a,const char *s);
       
       virtual void testMeToo(char c1,char c2) = 0;
   
       int publicVar;
       
       int (*handler)(int a,int b);
};
```


-------------------------------

Updated on 2026-07-19 at 19:11:59 +0000
