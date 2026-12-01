# cpp-templates-programs
C++ Templates Programs with simple examples demonstrating class templates, function templates, and generic programming concepts in C++.
# C++ Templates in C++

## About
This repository contains a simple C++ program demonstrating the concept of **Class Templates**.

Templates in C++ allow us to write generic code that works with different data types.

## Program Details

This program demonstrates:
- Creating a class template using `template <class T>`.
- Using a generic data type `T`.
- Creating objects with different data types.
- Displaying values using a member function.

## Source Code

File: `concept of Templates in C++.cpp`

```cpp
#include <iostream>
using namespace std;

template <class T>
class Demo
{
public:
    T value;

    void display()
    {
        cout << "Value = " << value << endl;
    }
};

int main()
{
    Demo<int> d1;
    d1.value = 10;
    d1.display();

    Demo<float> d2;
    d2.value = 5.5;
    d2.display();

    return 0;
}
```

## Output

```text
Value = 10
Value = 5.5
```

## Concepts Used
- C++ Programming
- Class Templates
- Generic Programming
- Data Types (`int` and `float`)

## How to Run

1. Clone or download this repository.
2. Open the C++ file in your code editor.
3. Compile the program:

```bash
g++ "concept of Templates in C++.cpp" -o templates
```

4. Run the program:

```bash
./templates
```

## Author
Created for learning and practicing C++ programming.

## License
This project is open for educational and learning purposes.
