Welcome to the C_Datastructures wiki!

This is an attempt to showcase some basic data structures implemented in C language. Generics are implemented in C language with help of void* data pointers. However that is not enough to make data structures generic in terms of data types. For example, for BST or heap implementation, we needs to compare data. Since a void pointer is used to achieve generics, so direct comparison is not possible. One has to inject function pointers for comparison or for printing (convert/to_string) for the data type being stored.
