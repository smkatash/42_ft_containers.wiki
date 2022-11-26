# 1. Array

Declaration:
`array<datatype, size> arrayName;`

Initialization:
`array<int,5> marks = {87, 98, 70, 90, 100};`

**Size of an array is Fixed.**

_Arrays are already there in C++, then why is it added in STL?_
_- C-style arrays don’t know their own size. But Array Containers know their own size. _
_So when passing an array to a function, we don’t need to pass it’s size unlike we do in C-type arrays._
_- C-style arrays worked and entirely accessed by pointers whereas Array Containers are not._
_Array Containers have more inbuilt functions than C-style arrays. So these are more efficient._