In this project, you will be getting started with Infrared Interactive's iteration of CraftyJS, a game library written in JavaScript. We will create a basic platformer, with walls outside of the screen that kills the player and add a death screen.
### Creating the HTML file
```HTML
<!DOCTYPE html>
<html>

<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width">
  <title>Infrared Game Engine</title>
</head>

<body>
  <div id="game"></div>

  <script type="text/javascript" src="https://rawgithub.com/craftyjs/Crafty/release/dist/crafty-min.js"></script>
  <script type="text/javascript" src="https://raw.githubusercontent.com/InfraRodney/Infrared-Crafty/main/core.js"></script> 
  <script type="text/javascript" src="./script.js"></script> <!-- MAKE A SCRIPT.JS FILE -->
</body>

</html>
```

### Creating the Player
Start out in the `script.js` file.
```javascript
// createPlayer(PlayerXPos, PlayerYPos, PlayerWidth, PlayerHeight, PlayerColor, PlayerSpeed, PlayerJump)
// This creates a player on the screen.
createPlayer(30, 0, 30, 30, "red", 200, 300);
```

### Creating the Floor
```javascript
// createFloor(FloorXPos, FloorYPos, FloorWidth, FloorHeight, FloorColor)
// This creates a floor on the screen.
createFloor(0, 240, 600, 10, "black");
```

### Creating the Death Borders
```javascript
// createDeathBarrier(DeathBorderXPos, DeathBorderYPos, DeathBorderWidth, DeathBorderHeight)
// This creates a death border that is off screen.
createDeathBarrier(-10, 0, 10, 1200);
createDeathBarrier(500, 0, 10, 1200);
```

## All Together Now
```javascript
createPlayer(30, 0, 30, 30, "red", 200, 300);
createFloor(0, 240, 600, 10, "black");
createDeathBarrier(-10, 0, 10, 1200);
createDeathBarrier(500, 0, 10, 1200);
```

The engine is highly readable and easy to use, making a platformer game in just 4 lines of code.