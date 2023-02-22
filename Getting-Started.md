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