---
title: examples/qtstyle.cpp

---

# examples/qtstyle.cpp



## Classes

|                | Name           |
| -------------- | -------------- |
| class | **[QTstyle_Test](Classes/class_q_tstyle___test.md)** <br>[A]() test class.  |




## Source code

```cpp

class QTstyle_Test
{
  public:


    enum TEnum { 
                 TVal1, 
                 TVal2, 
                 TVal3  
               } 

         *enumPtr, 

         enumVar;  
    

    QTstyle_Test();


   ~QTstyle_Test();
    

    int testMe(int a,const char *s);
       

    virtual void testMeToo(char c1,char c2) = 0;
   

    int publicVar;
       

    int (*handler)(int a,int b);
};
```


-------------------------------

Updated on 2026-07-21 at 19:07:56 +0000
