##Step 1: Make a meteor app

###Install meteor

Follow the steps at: https://www.meteor.com/install

###Create a meteor app

```shell
meteor create agar # creates a meteor application in the directory ./agar/
cd agar
meteor #starts the meteor application in the current directory
```

###Try it out

Surf to http://localhost:3000 and admire your new meteor application.

###IDE

To simplify your life use an IDE. Altough I intensely hate java applications, Webstorm is the handiest one available right now IMHO. If your hate feelings for Java are to strong you can also use Sublime Text or Atom (have a look at [this page](https://www.meteor.com/tools) for plugins).

Try out your IDE.

### Clean things up

Meteor adds some sample files to get you started. We don't need this so we will remove them.

```shell
rm -r ./*
```

##Step 2: Create some graphics using SVG

Make a new HTML file for our game canvas

```shell
touch canvas.html
```

Add an svg element with a coordinate system ranging from the bottom left (-200, -200) to the top right (200, 200). And append this SVG with some circles.

- A circle in the middle to indicate our Player's position
- A couple of black circles representing points
- A couple of violet circles representing the other players

Add some css to scale your vector graphics to fit the window.

```shell
touch stylesheet.css
```

## Step 3: Decouple data and UI

```shell
touch canvas.js
```

##Step 4: Move within the world

##Step 5: Synchronize the world

##Step 6: Synchronize the players

##Step 7: Add mouse controls