# Ex07 Smiley Drawing using HTML5 Canvas
## Date:28/11/26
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

## PROGRAM
emoji.html
```

<html>
    <head>
        <title>SMILEY</title>
        <style>
            canvas
            {
                border: 5px solid black;
                display: block;
                margin: auto;
            }
            h1
            {
                text-align: center;
            }
        </style>
    </head>
    <body>
        <h1>YAZHINIKA - 26004619</h1>

        <canvas id="graph" width="700" height="600"></canvas>

        <script>
            var c=document.getElementById('graph');
            var ctx=c.getContext('2d');

            ctx.beginPath();
            ctx.arc(350,350,225,0,2*Math.PI);
            ctx.fillStyle='plum';
            ctx.strokeStyle='purple';
            ctx.stroke();
            ctx.fill();

            ctx.beginPath();
            ctx.arc(250,250,25,0,2*Math.PI);
            ctx.fillStyle='black';
            ctx.fill();

            ctx.beginPath();
            ctx.arc(450,250,25,0,2*Math.PI);
            ctx.fillStyle='black';
            ctx.fill();

            ctx.beginPath();
            ctx.arc(350,365,100,0,Math.PI);
            ctx.fillStyle='black';
            ctx.strokeStyle='black';
            ctx.stroke();
            ctx.fill();
        </script>
    </body>
</html>
```


## OUTPUT
![alt text](image.png)h




## RESULT
Thus the program for creating Smiley using HTML5 Canvas graphics is successfully executed.
