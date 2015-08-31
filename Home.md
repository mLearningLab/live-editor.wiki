### Welcome to the Programmable Digital Puppet live-editor wiki!

This is a fork of [Khan/live-editor](https://github.com/Khan/live-editor) project for developing programable and articulated **digital puppets** for Khan Academy Javascript/ProcessingJS editor

### Install:
* Clone this project to your desktop.
* Copy `live-editor` folder to Apache home directory.
* Start Apache server.

### Demo:
* Open web browser at `localhost//live-editor/demos/simple/avatar.html`

### Puppet designs:
* Avatars are located at `build/images/puppets` folder.

### Puppet/Avatar API:
* Create any number of avatar objects
  * Create: `var avatar = new Avatar("panther");`
  * Existing avatar names: `squirrel`, `squirrel2`, `squirrel3`, `panther`, `pantera`
* To scale: `avatar.scale(0.25);`
* To draw:
  * Normal:  `avatar.draw(x,y);`
  * Testing: `avatar.drawPivots(x,y);`
* High-level animations:
  * Avatar waving (saludar):
    * To initialize: `avatar.setWave(frames);`
    * Inside draw function: `avatar.wave();`
* Move avatar articulations
  * Joints are values from 0 to 9, or names: 
    * 0. `Avatar.Head`, `Avatar.Cabeza` 
    * 1. `Avatar.LA`, `Avatar.BrazoIzq`
    * 2. `Avatar.LE`, `Avatar.CodoIzq`
    * 3. `Avatar.RA`, `Avatar.BrazoDer`
    * 4. `Avatar.RE`, `Avatar.CodoDer`
    * 5. `Avatar.Hip`, , `Avatar.Tail`, `Avatar.Cadera`, `Avatar.Rabo`
    * 6. `Avatar.LL`, `Avatar.PiernaIzq`
    * 7. `Avatar.LK`, `Avatar.RodillaIzq`
    * 8. `Avatar.RL`, `Avatar.PiernaDer`
    * 9. `Avatar.RK`, `Avatar.RodillaDer`
  * Total number of articulations: `Avatar.Joints`
  * Rotate one articulation: `avatar.rotate(0, degrees);`
  * Rotate puppet: `avatar.rotateAll(degrees);`
  * Adjust angle: `avatar.setAngle(1, 45);`
  * Get joint angle: `avatar.getAngle(avatar.Head);`
  * Set articulation range limit: `avatar.setLimit(avatar.Head, -15, 15);`
  * Set all angle limits: `avatar.setLimits([[-9,9],[0,100],...,[-20,20]]);`
  * Degrees are values between -180 and 180
* See [script md00 examples](https://gist.github.com/albertochiwas)
* Test [Programmable Digital Puppets](http://podcast.itch.edu.mx/live-code) 
