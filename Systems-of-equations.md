# Systems of equations

Khwarizmi also allows you to work with **systems of linear equations**. To be able to work with a system of equations, you'll have to create a LinearSystem object, with two linear equations as argument. For example:

`first_equation = SlopeIntercept('y = 2x + 3')`

`second equation = Standard('2x + 5y = 9')`

`SYSTEM = LinearSystem(first_equation, second_equation)`

Now you're good to go!

# Working with our system of equations

This is a list of properties and methods you can access and use with your system of equations. After the list, you'll find coding examples!

#### Properties

- **compatible** : returns True if the system is compatible; False otherwise.
- **solutions** : returns the number of solutions to this system of equations.

#### Methods

- **solve()** : returns the solution to this system of equations if any. 
- **graph()** : graphs the system of equations highlighting the solution (intersection of the lines) if any.

