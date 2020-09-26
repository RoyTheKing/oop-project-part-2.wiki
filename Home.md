
In this assignment i started working with Objects.
i define Classes and instantiate objects of those classes. 
The code in this assignment will be used in later assignments which will show my improvment.
the first part of the project was to develop a program to reason about points, lines, rectangles and their intersection.
the second part of the project was to use the GUI class to generate random pictures like the following:
![](https://user-images.githubusercontent.com/45967369/94341974-8d9ba380-0016-11eb-91ff-e9038518f38b.png)

In this image, we have 10 lines, drawn in black. The middle point in each line is indicated in blue, while the intersection points between the lines are indicated in red (the points are filled circles with a radius of 3).

in the third part of the project ,  We want to see many bouncing balls. In this task, i created a program called MultipleBouncingBallsAnimation. This program is invoked from the commandline, and each argument is a size of a Ball:

> java -cp biuoop-1.4.jar:. MultipleBouncingBallsAnimation 12 2 3 4 2 9
This will create an animation with 6 balls, of sizes 12, 2, 3, 4, 2 and 9 respectively. Each ball will start in a random location on the screen. Each ball will start with a different speed -- we want larger balls to be slower (but balls above size 50 can all have the same slow speed). Each ball will change direction when hitting the window border.
the image will look like that:
![image](https://user-images.githubusercontent.com/45967369/94345315-b1b6af00-002d-11eb-800f-897aaf446460.png)

