---
title: examples/mux.vhdl
summary: 2:1 Mux using with-select 

---

# examples/mux.vhdl

2:1 Mux using with-select 

## Classes

|                | Name           |
| -------------- | -------------- |
| class | **[mux_using_with](Classes/classmux__using__with.md)** <br>Mux entity brief description Detailed description of this mux design element.  |




## Source code

```vhdl
-------------------------------------------------------
-------------------------------------------------------

library ieee;
    use ieee.std_logic_1164.all;


entity mux_using_with is
    port (
        din_0   : in  std_logic;
        din_1   : in  std_logic;
        sel     : in  std_logic;
        mux_out : out std_logic
    );
end entity;

architecture behavior of mux_using_with is
begin
    with (sel) select
    mux_out <= din_0 when '0',
               din_1 when others;
end architecture;
```


-------------------------------

Updated on 2026-07-21 at 18:47:53 +0000
