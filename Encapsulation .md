# 🐍 Python OOP: Encapsulation with Private Members

## 🎯 AIM

To implement **Encapsulation** in Python by defining a class `Rectangle` with **private member variables** `__length` and `__breadth`.

## 🧠 ALGORITHM

1. **Start** the program.
2. **Define** class `Rectangle` with private attributes `__length` and `__width` initialized in `__init__(self, length, width)`.
3. **Define** `show(self)` to print `__length` and `__width`.
4. **Define** getter methods `get_length(self)` and `get_width(self)` to return `__length` and `__width`.
5. **Create** object `r = Rectangle(5, 3)`.
6. **Call** `r.show()` to print `5` and `3`.
7. **Stop**.

## 💻 Program

class Rectangle:

    def __init__(self, length, width):
    
        self.__length=length
        
        self.__width=width
        
    def show(self):
    
        print(self.__length)
        
        print(self.__width)
        
    def get_length(self):
    
        return self.__length
        
    def get_width(self):
    
        return self.__width
        
r=Rectangle(5, 3)

r.show()

## Output

<img width="272" height="170" alt="Screenshot 2026-12-20 203020" src="https://github.com/user-attachments/assets/6260acbb-da84-46ba-b342-6b6135fb0b15" />

## Result

Successfully wrote a Python program to implement **Encapsulation** in Python by defining a class `Rectangle` with **private member variables** `__length` and `__breadth`.
