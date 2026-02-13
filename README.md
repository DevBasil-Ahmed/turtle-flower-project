# turtle-flower-project

"""
Create a vibrant pink flower featuring a shaded yellow center, evenly spaced petals, 
and a sturdy green stem. Complete the scene with rich brown soil
layered under the top of a line of green resembling the grass. The
objective is to demonstrate diverse turtle 
commands, loops, movements, and functions from units 1.1-1.9.
"""
speed(5)

# Petal function: Creates pink filled circle (radius 20) for flower petals
def petal():
    color("pink")
    begin_fill()
    circle(20)
    end_fill()

# Stem: Thick green line (length 100, width 4) positioned vertically
pensize(4)
left(90)
color("green")
forward(100)
left(90)

# Petals: 7 evenly spaced around stem top using loop + absolute positioning
penup()
for i in range(7):
    setposition(0,100)
    pendown()
    petal()
    penup()
    left(60)
    penup()

# Center: Yellow filled circle (radius 20) offset slightly for shading effect
penup()
setposition(-18,110)
color("yellow")
begin_fill()
circle(20)
end_fill()

# Sunlight highlight: Thin khaki line from ground to shade flower base
pensize(1)
color("khaki")
pendown()
setposition(-55,-25)
pendown()
backward(120)
forward(20)

# Grass layer: Thick dark green horizontal line (-420 width) across base
pensize(10)
color("dark green")
penup()
setposition(-200,0)
pendown()
right(60)
backward(420)

# Soil base: Brown filled rectangle layered under grass to resemble roots.
color("brown")
begin_fill()
pendown()
setposition(200,-200)
forward(400)
right(45)
forward(280)
end_fill()

First CodeHS Turtle flower project
