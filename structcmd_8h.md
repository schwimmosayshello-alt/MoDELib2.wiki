---
title: examples/structcmd.h
summary: A Documented file. 

---

# examples/structcmd.h

[A](class_a) Documented file.  [More...](#detailed-description)

## Types

|                | Name           |
| -------------- | -------------- |
| typedef unsigned int | **[UINT32](structcmd_8h#typedef-uint32)** <br>[A](class_a) type definition for a .  |

## Functions

|                | Name           |
| -------------- | -------------- |
| int | **[open](structcmd_8h#function-open)**(const char * pathname, int flags)<br>Opens a file descriptor.  |
| int | **[close](structcmd_8h#function-close)**(int fd)<br>Closes the file descriptor _fd_.  |
| size_t | **[write](structcmd_8h#function-write)**(int fd, const char * buf, size_t count)<br>Writes _count_ bytes from _buf_ to the filedescriptor _fd_.  |
| int | **[read](structcmd_8h#function-read)**(int fd, char * buf, size_t count)<br>Read bytes from a file descriptor.  |

## Attributes

|                | Name           |
| -------------- | -------------- |
| int | **[errno](structcmd_8h#variable-errno)** <br>Contains the last error code.  |

## Detailed Description

[A](class_a) Documented file. 

Details. 

## Types Documentation

### typedef UINT32

```cpp
typedef unsigned int UINT32;
```

[A](class_a) type definition for a . 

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

Updated on 2026-07-28 at 15:18:38 +0000
