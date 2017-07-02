# Welcome to the bythelee wiki!

This wiki contains the development documentation for the bythelee project.

## Overview

bythelee is a Javascript client side sailing simulation engine. The engine itself relies upon the [three.js](https://github.com/mrdoob/three.js) 3D library, primarily for the geometry and Object3D classes.

bythelee also includes the following UI implementations, run from the HTML file https://github.com/leeboardtools/bythelee/blob/master/public_html/index.html:

* An overhead 2D boat simulation. This utilizes [Phaser CE](https://github.com/photonstorm/phaser-ce) as the game engine.

Both three.js and Phaser CE are included directly in this repositories via the following:

* https://github.com/leeboardtools/bythelee/blob/master/public_html/js/three.js (development only)
* https://github.com/leeboardtools/bythelee/blob/master/public_html/js/three.min.js (minimized version)
* https://github.com/leeboardtools/bythelee/blob/master/public_html/js/phaser.js (development only)
* https://github.com/leeboardtools/bythelee/blob/master/public_html/js/phaser.min.js (minimized version)

## Sailing Simulation Engine Details

## Unit Testing
bythelee's unit tests are based on [QUnit](https://github.com/qunitjs/qunit). The HTML file https://github.com/leeboardtools/bythelee/blob/master/public_html/unit-tests.html runs the unit tests.

