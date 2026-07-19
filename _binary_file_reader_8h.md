---
title: IO/BinaryFileReader.h

---

# IO/BinaryFileReader.h



## Namespaces

| Name           |
| -------------- |
| **[model](Namespaces/namespacemodel.md)**  |

## Classes

|                | Name           |
| -------------- | -------------- |
| class | **[model::BinaryFileReader](Classes/classmodel_1_1_binary_file_reader.md)** <br>[A](Classes/class_a.md) class template that reads generic binary files containing arrays of DataType elements.  |




## Source code

```cpp
/* This file is part of MoDELib, the Mechanics Of Defects Evolution Library.
 *
 *
 * MoDELib is distributed without any warranty under the
 * GNU General Public License (GPL) v2 <http://www.gnu.org/licenses/>.
 */

#ifndef model_BINARYFILEREADER_H_
#define model_BINARYFILEREADER_H_

#include <iostream>
#include <fstream>
#include <string>
#include <assert.h>
#include <vector>
#include <cmath>

namespace model
{
    
    template <typename DataType>
    class BinaryFileReader : public std::vector<DataType>
    {
        
        static constexpr size_t _bytes_in_Type=sizeof (DataType);

        
        std::ifstream::pos_type _bytes_in_file;
        bool _success;
        
    public:
        
        BinaryFileReader(const std::string& filename) :
        /* init list */ _bytes_in_file(0)
        /* init list */,_success(false)
        {
//            this->clear();
            
            // open file with the ios::ate flag in order to set the get pointer at the end of the file.
            std::ifstream file (filename.c_str(), std::ios::in|std::ios::binary|std::ios::ate);
            
            if (file.is_open())
            {
                
                // Since the get pointer is at the end of the file, call file.tellg() to obtain the number of bytes in the file
                _bytes_in_file = file.tellg();
                
                // The number of bytes in the file must be a multiple of the number of bytes in Type
                assert((_bytes_in_file%_bytes_in_Type)==0 && " Incorrect format.");
                
                // Calculate how many element of type Type are in the file
                const size_t _array_size = _bytes_in_file/_bytes_in_Type;
                this->resize(_array_size);
                
                // resize memblock with _array_size
                
                // bring back the get pointer to the beginning of the file
                file.seekg (0, std::ios::beg);
                
                // read the file into memblock
                file.read (reinterpret_cast<char*>(this->data()), _bytes_in_file);
                
                // close the file
                file.close();
                
                _success=true;
            }
            else
            {
                std::cout << "Unable to open file "<<filename<<std::endl;
            }
            
        }
        
        size_t bytes() const
        {
            return _bytes_in_file;
        }
        
        const bool& success() const
        {
            return _success;
        }

    };
    
} // namespace model
#endif
```


-------------------------------

Updated on 2026-07-19 at 19:11:59 +0000
