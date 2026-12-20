## 🐍 Python OOP: Abstract Class & Method Example

## 🎯 AIM

To create an **abstract class** named `Shape` with an **abstract method** `calculate_area`, and implement this method in two subclasses: `Rectangle` and `Circle`.

## 🧠 ALGORITHM

1. **Start** and import `ABC` from `abc`.
2. **Define** base class `Shape(ABC)` with an empty `calculate_area(self)` method.
3. **Define** `Rectangle(Shape)` (`length = 5`, `breadth = 3`) with `calculate_area(self)` returning `length * breadth`.
4. **Define** `Circle(Shape)` (`radius = 4`) with `calculate_area(self)` returning `3.14 * radius * radius`.
5. **Create** objects `rec = Rectangle()` and `cir = Circle()`.
6. **Call** `calculate_area()` on both objects and print the results (`15` and `50.24`).
7. **Stop**.


## 💻 Program

from abc import ABC

class Shape(ABC):

    def calculate_area(self):
    
        pass
        
class Rectangle(Shape):

    length = 5
    
    breadth =3 
    
    def calculate_area(self):
    
        return self.length * self.breadth
        
class Circle(Shape):

  radius = 4
  
  def calculate_area(self):
  
      return 3.14 * self.radius * self.radius
      
rec = Rectangle()

cir = Circle()

print("Area of a rectangle:", rec.calculate_area()) 

print("Area of a circle:", cir.calculate_area())

## Output

<img width="575" height="177" alt="Screenshot 2026-12-20 195524" src="https://github.com/user-attachments/assets/959a28a8-3f99-4964-bd48-394a61141119" />

## Result

Successfully wrote a Python program to **abstract class** named `Shape` with an **abstract method** `calculate_area`, and implement this method in two subclasses: `Rectangle` and `Circle`.
