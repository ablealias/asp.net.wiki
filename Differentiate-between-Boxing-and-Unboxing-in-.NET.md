When a **_value type_** is converted to an **_object type_**, the process is known as **_boxing_**; whereas, when an **_object type_** is converted to a**_ value type_**, the process is known as **_unboxing_**. Boxing and unboxing enable value types to be treated as objects. Boxing a value type packages it inside an instance of the **_Object reference type_**. This allows the value type to be **_stored on the garbage collected heap_**. **_Unboxing_** extracts the value type from the object. In this example, the integer variable i is boxed and assigned to object obj.

````
int i = 123; 
object obj = i; /* Thi line boxes i. */ 
/* The object obj can then be unboxed and assigned to integer variable i: */ 
i = (int)obj; // unboxing
````