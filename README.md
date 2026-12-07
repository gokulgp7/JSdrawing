# JavaScript-Based Drawing Application (Ex. No: 07)

A simple HTML5 Canvas drawing application that lets users draw **Line**, **Rectangle**, and **Circle** shapes interactively using mouse events.

## Aim
To develop a JavaScript-based drawing application using HTML5 Canvas to draw shapes such as Line, Rectangle, and Circle.

## Features
- Shape selection: Line, Rectangle, Circle
- Draw by clicking and dragging on the canvas (mousedown to start, mouseup to finish)
- Live preview while dragging
- Adjustable stroke color and line width
- Undo last shape and Clear canvas

## How to Run
1. Open `index.html` in any modern web browser (Chrome, Edge, Firefox, etc.).
2. Select a shape from the drop-down list.
3. Press and hold the mouse button on the canvas, drag to the desired end point, and release to draw.

## Files
- `index.html` - The complete application (HTML, CSS, and JavaScript in one file)

## How It Works (Algorithm)
1. Create an HTML page with a `<canvas>` element as the drawing area.
2. Add a drop-down list to select the shape (Line, Rectangle, or Circle).
3. Obtain the canvas 2D context using `getContext("2d")`.
4. Capture the starting coordinates on `mousedown`.
5. Capture the ending coordinates on `mouseup`.
6. Determine the selected shape from the drop-down list.
7. Draw the selected shape:
   - **Line:** `moveTo()` and `lineTo()`
   - **Rectangle:** `strokeRect()`
   - **Circle:** `arc()` (radius computed from start/end points)
8. Display the drawn shape on the canvas.

## Result
A JavaScript-based drawing application was successfully developed using HTML5 Canvas. The application enables users to draw Lines, Rectangles, and Circles interactively using mouse events.
