# Linear equations

Linear equations are highly supported by the package, and a vast amount of operations can be easily evaluated using a simple set of methods. But first things first! You'll need to create a Linear object.

# Creating a Linear equation

To operate with linear equations, we have to create an instance of the class that corresponds to this linear equation's form. Available classes are **SlopeIntercept**, **PointSlope** and **Standard**. Depending on the form of your equation, you'll create an instance of one of them. Here's some sample code.

`my_standard_equation = Standard('2x + 5y = 9')`

`my_slope_intercept_equation = SlopeIntercept('y = 2x + 9')`

`my_point_slope_equation = PointSlope('y - 6 = 2(x - 2)')`

Note that the equation is passed as an argument for the class as a string. If you don't know the form of your equation, you can simply say:

`my_equation = Linear('y = 2x + 3')`.

Khwarizmi will detect the form of this equation and will treat it as an instance of its proper class. Nevertheless, though this will work, it is not recommended for the sake of specificity.

# Working with my linear equation

This is a list of the methods and attributes we can access and use for linear equations. After the list, you'll find coding examples!

### Attributes

- **form** : returns as a string the form of this linear equation.
- **x_mult** : returns the value by which x is multiplied as a string.
- **y_mult** : returns the value by which y is multiplied as a string.
- **slope** : returns the slope of this linear equation.
- **y_intercept** : returns the y intercept of this linear equation.

### Methods

- **get_point**(int: _x_value_) : returns the point formed by this equation when x equals x_value.
- **points**(int: _a_, int: _b_) : returns the set of points formed by this equation for values of x from a to b.
- **graph**(list of tuples: _points_, str: _y_label_, str: _x_label_) : plots a graph of the points passed as argument for this equation, with
optional labels for the y and the x axis.
- **solve_for**(str: _variable_, int/float: _value_, bool: _show_) : solves the equation when variable ('x' or 'y') is equal to value. If the optional argument _show_ is __True__ the sorted equation will be printed with the variable replaced by the value. 
- **express_as**(str: _form_) : returns this equation as an instance of the class form and expressed as that form.

#### [See some examples](https://github.com/lpereyrasantiago/khwarizmi/blob/master/docs/sample_code.md)

