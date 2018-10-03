This is a basic tutorial that will show you the very basics of khwarizmi. We'll be using Python IDLE, so start your engines and may the best coder..! Wait. That's from a different show.

#### Installing khwarizmi

The first step will be installing khwarizmi via pip. To install pip, you should run the following code in your terminal:

`sudo apt-get install python3-pip`

To install khwarizmi, write

`pip3 install khwarizmi --user`

A message should notify you of the success of the process. Let's go the the IDLE.

#### Baby steps

Open IDLE 3 and type the following

`from khwarizmi import equations`

This imports the equations module from the khwarizmi library. This module allows us to work with basic algebraic equations of the form x = a + b + c + ... n, where x is an unknown value. 

To work with an equation of this sort, we have to create an instance of the Equation class and pass our equation as an argument. For convenience, we will save that instance on a variable named _equation_. So write the following on your IDLE:

`equation = equations.Equation('5x = 10 + 5 - 25')`

We are saving an instance of the Equation class, from the equations module of khwarizmi, on the equation variable. The algebraic operation of this equation is 5x = 10 + 5 - 25. Now let's write

`equation.sort_equation()`

which should return our equation sorted and ready to be solved, like this:

`x = (10+5-25)/5`

We can solve our equation with no need of sorting it first; khwarizmi will do it for us. We must simply say

`equation.solve()`

This will return

`-2`

which is the value of x for this equation. Cool!

#### Linear equations

Now this were simply baby steps. The real power of khwarizmi relies on linear equations. To be able to work with them, we must import the linear module. To do so, we write

`from khwarizmi import linear`

There are three forms under which a linear equation can be written: Slope-Intercept, Standard and Point-Slope. If you don't know them, google them and continue after you know at least one of them.

In this example, we will be working with Slope-Intercept form. Again, we must create an instance of the Slope-Intercept class with a Slope-Intercept equation as an argument. Write

`equation = linear.SlopeIntercept('y = 2x + 5')`

Now you have that instance saved on the equation variable. There are tons of things you can do with a linear equation. To start with the basics, let's solve it! Linear equations must be provided with a value of y or x to be solved; so let's say we want to solve this equation when x equals 5. Then we write

`equation.solve_for('x', 5)`

which will return 15. This means y equals 15 when x equals 5. Cool! But let's do some more things. Let's say we want to know a set of points formed by this equation. We want to save this into a variable named points. Then we do

`points = equation.points(5, 10)`

This returns all the points formed by this equation for values of x from 5 to 10. Write

`print(points)`

and you should see this:

`[(5, 15), (6, 17), (7, 19), (8, 21), (9, 23), (10, 25)]`

As you can see, points are tuples, and a set of points is a list of tuples.

To wrap this up, we'll graph our equation with this points. To graph a linear equation, we use the graph() method, which takes a set of points as argument. Since we have our set of points saved on our variable _points_, we can say

`equation.graph(points)`

If you have matplotlib installed (which is a requirement), you should see the line of your linear equation graphed.

There's a lot more you can do, but I think this is enough for you get the grip of it! To see more methods and attributes you can use an access with khwarizmi, refer to more advanced pages of this Wiki.
