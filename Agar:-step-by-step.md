##Step 1: Make a meteor app

###Install meteor

Follow the steps at: [meteor.com/install](https://www.meteor.com/install)

On Windows you might be prompted to create a Meteor account: this is not mandatory, you can skip that step.

If you already had Meteor installed, make sure your installation is up to date:

```shell
meteor update
```
###Create a Meteor app

```shell
meteor create agar # creates a meteor application in the directory ./agar/
cd agar # changes directory to agar
meteor #starts the meteor application residing in the current (agar) directory
```
If Windows Firewall blocked something (e.g. *Evented I/O for V8 JavaScript*) you can safely click *allow access* for both public and private networks.

###Try it out

Surf to [http://localhost:3000](http://localhost:3000) and admire your new meteor application.

###IDE

To make your life easier you should use an IDE (integrated development environment) or a capable code editor. Altough I intensely hate Java applications, Webstorm *is* the handiest one available right now. Alternatively, you can also use Sublime Text or Atom, but those require some additional set-up. Have a look at [the Meteor website](https://www.meteor.com/tools) for some suggestions and links to the useful Meteor plugins.

Open the agar project directory in your editor and play around a bit. Don't be afraid to break things, we will not use the default sample files, in fact after you are done it's time to clean up the project.

### Clean things up

Meteor added some sample files to get you started. Your project should look like this:

```shell
├── client
│   ├── main.css
│   ├── main.html
│   └── main.js
├── package.json
└── server
    └── main.js

2 directories, 5 files
```
If you don't see the `client` and `server` folder you probably have an outdated version of Meteor installed. In that case take a look at step 1, update Meteor and recreate the agar project.

Delete all the `html`, `css`, `js` and `json` files. That leaves you with a nice, fresh, empty project:

```shell
├── client
└── server

2 directories, 0 files
```

Note: on Windows you will see files and folders starting with a dot, those are hidden on Mac and Linux and **should not be deleted**.

##Step 2: Create some graphics

### 2.1: Create vector graphics

Okay, it's time to start drawing circles in your browser!

Add an empty `canvas.html` file inside the `client` directory. You can use the command line to quickly do this. The file should automatically appear in your editor.

*Mac / Linux:*

```shell
touch client/canvas.html #creates an empty file inside the client directory
```

*Windows:*

```shell
type nul >> client/canvas.html
```

Add a `<head>` and a `<body>` element to your HTML file. Inside the `<body>` you will add an SVG (Scalable Vector Graphics) element. SVG elements have their own viewports and coordinate systems.

We want to render the circle of the player in the center of the screen. The coordinate system looks like this, however:

![Grid](https://developer.mozilla.org/@api/deki/files/78/=Canvas_default_grid.png)

Note how the top-left corner has the coordinate (0,0).

We want the circle you control to appear in the middle of the screen. It would make sense to have (0,0) as our center coordinate. We all know you *are* the center of the universe, aren't you? Therefore, when creating the `<svg>` element you should make sure the `viewBox` top-left corner is set at (-200, -200) and has a height and width of 400. (these are so-called *[user units](https://developer.mozilla.org/en-US/docs/Web/SVG/Tutorial/Positions)*, in case you're wondering).

Here's a little code snippet to get you on your way:

```html
<svg viewBox="-200 -200 400 400">

<!-- your balls here! -->

</svg>
```

Now add some circles:

1. A circle in the middle (which you will control later on)
2. A few smaller "food" circles scattered around the field
3. A few bigger circles representing other players

Here is how you create a basic circle element:

```html
<circle cx="0" cy="0" r="20" fill=lightBlue />
```

Take a look at [this list of named colors](http://www.december.com/html/spec/colorsvg.html) if you want to play around with different colors.

### 2.2: Scale the vector graphics

As you may have noticed, the viewport does not fit the browser window. If you make your browser smaller, the view gets clipped. To fix that we'll need to throw some CSS into the mix.

Create a new `css` file in the `client` folder. Using CSS you can scale the `<svg>` element to fit the browser window.

*Mac / Linux:*

```shell
touch client/stylesheet.css
```

*Windows:*

```shell
type nul >> client/stylesheet.css
```

Inside the `css` file you should add some rules which apply to the `height` and `width` of the `<svg>` element:

```css
svg {

/* your rules here */

}
```

Here's a tip, take a look at [relative css lengths](https://developer.mozilla.org/en/docs/Web/CSS/length#Viewport-percentage_lengths).

## Step 3: Decouple data and UI
Okay now you have a feel for how to draw visuals in a browser window. You created some circles and fooled around with the coordinates and radii (strange word, but *radiusess* isn't much better).

Here's the problem: you hardcoded the circles onto the canvas. The data ( x, y, radius) and the UI (the circle element) are *tightly coupled*. We don't want that, because updating the data is now way too complicated. **It's time to *decouple*!**

Create an empty JavaScript file.

*Mac / Linux:*

```shell
touch client/canvas.js
```

*Windows:*

```shell
type nul >> client/canvas.js
```

This JavaScript file will contain helper functions and properties that can be used in the `canvas.html` file. To link a helper to a template

##Step 4: Move within the world

##Step 5: Synchronize the world

### 5.1 Sync the food

### 5.2 Sync the players

##Step 6: Move the players

### 6.1 Add mouse controls

### 6.2 Limit players within bounds

##Step 7: Eating behavior

### 7.1 Food

### 7.2 Players