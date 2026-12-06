# Dreamy-Pink-Rose
A beautiful pink rose bouquet with elegant flowers, green leaves, sparkling stars and a dreamy aesthetic.
import turtle

import random

screen = turtle.Screen()

screen.setup(900, 800)

screen.bgcolor("#100d20")

screen.title("Dreamy Pink Rose")

t = turtle.Turtle()

t.speed(0)

t.hideturtle()

# Rose petals

colors = ["#ff4f91", "#ff75aa", "#ff9fc5", "#ffd0df"]

for layer in range(4):

    for i in range(12):

        t.penup()

        t.goto(0, 0)

        t.setheading(i * 30 + layer * 10)

        t.forward(layer * 5)

        t.pendown()

        t.color(colors[layer])

        t.begin_fill()

        t.circle(45 + layer * 8, 60)

        t.left(120)

        t.circle(45 + layer * 8, 60)

        t.end_fill()

# Flower center

t.penup()

t.goto(0, 0)

t.dot(25, "#ffe5a3")

# Stem

t.goto(0, -5)

t.setheading(270)

t.color("#36c978")

t.pensize(10)

t.pendown()

t.forward(240)

# Leaves

for direction in [45, 135]:

    t.penup()

    t.goto(0, -130)

    t.setheading(direction)

    t.pendown()

    t.color("#36c978")

    t.begin_fill()

    t.circle(65, 70)

    t.left(110)

    t.circle(65, 70)
    t.end_fill()

# Sparkles

for i in range(45):

    t.penup()

    t.goto(random.randint(-350, 350),

           random.randint(-330, 330))

    t.dot(random.randint(2, 5), "#ffe6a8")

turtle.done()
