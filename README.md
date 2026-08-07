# spider-cursor-animation
An interactive spider cursor animation built using HTML5 Canvas, CSS, and Vanilla JavaScript with smooth real-time cursor tracking.



**"My project is a Spider Cursor Animation built using HTML, CSS and Vanilla JavaScript.**

I started with HTML and created a Canvas, which works like a digital drawing board. CSS is used for the basic styling and full-screen layout.

The main functionality is handled by JavaScript. First, JavaScript accesses the canvas and creates a 2D drawing context. Then I track the mouse position using the mousemove event.

I created a spider using basic Canvas shapes. The body and head are circles, while the eight legs are created using lines inside a loop.

To make the spider look like it is walking, I used the sine function. The sine value continuously changes, so I use it to move the legs back and forth.

For smooth cursor following, I don't directly set the spider's position equal to the mouse position. Instead, I calculate the difference between the mouse and spider position and move the spider a small amount toward the cursor on every frame.

Finally, I use requestAnimationFrame to continuously update and redraw the spider. So the complete flow is mouse tracking, position calculation, movement, leg animation, and redrawing.

Through this project, I learned how HTML Canvas and JavaScript can be combined to create real-time interactive animations."**
