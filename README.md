# PROGRAM24
import turtle

x = turtle.Turtle()
x.speed(0)

def square(angle):
    x.forward(100)
    x.right(angle)
    x.forward(100)
    x.right(angle)
    x.forward(100)
    x.right(angle)
    x.forward(100)
    x.right(angle + 10)

for i in range(36):
    square(90)

turtle.done()

Output:picture
