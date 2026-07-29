---
title: examples/jdstyle.cpp

---

# examples/jdstyle.cpp



## Classes

|                | Name           |
| -------------- | -------------- |
| class | **[Javadoc_Test](class_javadoc___test)**  |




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

Updated on 2026-07-29 at 15:47:15 +0000
