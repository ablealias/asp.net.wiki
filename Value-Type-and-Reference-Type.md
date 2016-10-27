Data Types are implemented based on their classification. Data types can be classified according to whether a variable of a particular type stores **its own data** or **a pointer to the data**. If it stores its own data it is a **`value type`**; if it holds a pointer to data elsewhere in memory it is a **`reference type`**.

## Value Types
A data type is a value type if it **_holds the data within its own memory allocation_**. Value types include the following:
* All numeric data types
* Boolean, Char, and Date
* All structures, even if their members are reference types
* Enumerations

## Reference Types
A reference type contains **_a pointer to another memory location that holds the data_**. Reference types include the following:
* String
* All arrays, even if their elements are value types
* Class types, such as Form
* Delegates

_A class is a reference type. _
