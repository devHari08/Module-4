# Classes and Objects in Python: Calculate the Area of a Circle

## 🎯 Aim
To write a Python program that calculates the **area of a circle** based on the radius provided by the user. This program uses a class named `cse` and a method `mech` to perform the calculation.

## 🧠 Algorithm
1. **Get user input**: Take the radius of the circle as input from the user.
2. **Define the class**: Create a class named `cse`.
3. **Define the method**: Inside the class, define the method `mech` to calculate the area of the circle using the formula:  
   Area = pi *r^2 
4. **Execute the program**: Create an object of the class and call the method with the radius value.

## 🧾 Program

```
import math
r=int(input('Enter the radius: '))
class cse:
    def mech(self,r):
        self.r=r
        area=math.pi*(r**2)
        return f'{area:.4f}'
obj=cse()
print(f'The area is {obj.mech(r)}')


```
## Output
<img width="205" height="40" alt="image" src="https://github.com/user-attachments/assets/f4566279-3df5-4029-8b3a-8bd7c214bb6b" />

## Result
Successfully wrote a Python program that calculates the **area of a circle** based on the radius provided by the user. This program uses a class named `cse` and a method `mech` to perform the calculation.
