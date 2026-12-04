# Ex07 Smiley Drawing using HTML5 Canvas
## Date:04/12/2026
## Ref No:26017865

## AIM:
To design a web application to draw a smiley face using HTML5 Canvas and JavaScript.

## DESIGN STEPS:

### Step 1:
Create an HTML5 web page with a Canvas element for drawing the smiley face.

### Step 2:
Set the width and height of the Canvas and define its drawing area.

### Step 3:
Use JavaScript to obtain the Canvas context and draw the circular face using the arc() method.

### Step 4:
Use different colors and drawing methods to create the face, eyes, nose and smiling mouth.

### Step 5:
Use CSS to create an attractive webpage and properly align the Canvas.

### Step 6:
Validate the HTML and CSS code and execute the web application in Localhost.

## PROGRAM:
```
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Draw a Smiley Face</title>

  <style>
    body {
      font-family: Arial, sans-serif;
      text-align: center;
      background-image: url("back.jpg");
      background-size: cover;
      background-position: center;
      background-repeat: no-repeat;
      background-attachment: fixed;
      padding: 30px;
    }

    canvas {
      max-width: 100%;
      background: white;
      border: 2px solid #333;
      border-radius: 8px;
    }
  </style>
</head>
<body>
  <h1>Smiley Face</h1>

  <canvas id="smileyCanvas" width="300" height="300">
    Your browser does not support HTML Canvas.
  </canvas>

  <script>
    const canvas = document.getElementById("smileyCanvas");
    const ctx = canvas.getContext("2d");

    // Draw the yellow face
    ctx.beginPath();
    ctx.arc(150, 150, 110, 0, Math.PI * 2);
    ctx.fillStyle = "#FFD93D";
    ctx.fill();
    ctx.lineWidth = 4;
    ctx.strokeStyle = "#222";
    ctx.stroke();

    // Draw the eyes
    ctx.fillStyle = "#222";
    ctx.beginPath();
    ctx.arc(115, 120, 10, 0, Math.PI * 2);
    ctx.arc(185, 120, 10, 0, Math.PI * 2);
    ctx.fill();

    // Draw the smile
    ctx.beginPath();
    ctx.arc(150, 145, 60, 0.2, Math.PI - 0.2);
    ctx.lineWidth = 6;
    ctx.lineCap = "round";
    ctx.strokeStyle = "#222";
    ctx.stroke();
  </script>
</body>
</html>
```

## OUTPUT:
![alt text](<Screenshot 2026-12-04 104438.png>)


## RESULT:
Thus the program for creating Smiley using HTML5 Canvas graphics is successfully executed.
