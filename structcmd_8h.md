---
title: examples/structcmd.h
summary: A Documented file. 

---

# examples/structcmd.h

[A](Classes/class_a.md) Documented file.  [More...](#detailed-description)

## Types

|                | Name           |
| -------------- | -------------- |
| typedef unsigned int | **[UINT32](Files/structcmd_8h.md#typedef-uint32)** <br>[A](Classes/class_a.md) type definition for a .  |

## Functions

|                | Name           |
| -------------- | -------------- |
| int | **[open](Files/structcmd_8h.md#function-open)**(const char * pathname, int flags)<br>Opens a file descriptor.  |
| int | **[close](Files/structcmd_8h.md#function-close)**(int fd)<br>Closes the file descriptor _fd_.  |
| size_t | **[write](Files/structcmd_8h.md#function-write)**(int fd, const char * buf, size_t count)<br>Writes _count_ bytes from _buf_ to the filedescriptor _fd_.  |
| int | **[read](Files/structcmd_8h.md#function-read)**(int fd, char * buf, size_t count)<br>Read bytes from a file descriptor.  |

## Attributes

|                | Name           |
| -------------- | -------------- |
| int | **[errno](Files/structcmd_8h.md#variable-errno)** <br>Contains the last error code.  |

## Detailed Description

[A](Classes/class_a.md) Documented file. 

Details. 

## Types Documentation

### typedef UINT32

```cpp
typedef unsigned int UINT32;
```

[A](Classes/class_a.md) type definition for a . 

Details. 



## Functions Documentation

### function open

```cpp
int open(
    const char * pathname,
    int flags
)
```

Opens a file descriptor. 

**Parameters**: 

  * **pathname** The name of the descriptor. 
  * **flags** Opening flags. 


### function close

```cpp
int close(
    int fd
)
```

Closes the file descriptor _fd_. 

**Parameters**: 

  * **fd** The descriptor to close. 


### function write

```cpp
size_t write(
    int fd,
    const char * buf,
    size_t count
)
```

Writes _count_ bytes from _buf_ to the filedescriptor _fd_. 

**Parameters**: 

  * **fd** The descriptor to write to. 
  * **buf** The data buffer to write. 
  * **count** The number of bytes to write. 


### function read

```cpp
int read(
    int fd,
    char * buf,
    size_t count
)
```

Read bytes from a file descriptor. 

**Parameters**: 

  * **fd** The descriptor to read from. 
  * **buf** The buffer to read into. 
  * **count** The number of bytes to read. 



## Attributes Documentation

### variable errno

```cpp
int errno;
```

Contains the last error code. 

**Warning**: Not thread safe! 


## Source code

```cpp

#define MAX(a,b) (((a)>(b))?(a):(b))
typedef unsigned int UINT32;
int errno;
int open(const char *,int);
int close(int);
size_t write(int,const char *, size_t);
int read(int,char *,size_t);
```


-------------------------------

Updated on 2026-07-28 at 14:36:37 +0000
