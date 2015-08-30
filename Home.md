### Welcome to the Animate Avatar live-editor wiki!

This is a fork of [Khan/live-editor](https://github.com/Khan/live-editor) project for developing programable and articulated **digital puppets** for Khan Academy Javascript/ProcessingJS editor

### Install:
* Clone this project to your desktop.
* Copy `live-editor` folder to Apache home directory.
* Start Apache server.

### Demo:
* Open web browser at `localhost//live-editor/demos/simple/avatar.html`

### Puppet designs:
* Existing avatars names: `squirrel`, `panther`.
* Avatar are located at `build/images/puppets` folder.

### Puppet/Avatar API:
* To create: `var avatar = new Avatar("panther");`
* To scale: `avatar.scale(0.25);`
* To draw:
  * Normal:  `avatar.draw(x,y);`
  * Testing: `avatar.drawPivots(x,y);`
* High-level animations:
    * Avatar waving (saludar):
      * `avatar.setWave(frames);`
      * `avatar.wave(); // inside draw function`
* To animate: `avatar.rotate(joint,degrees);`
    * Total number of joints or articulations: `Avatar.Joints`
    * Valid joint values are: 
        * `Avatar.Head`, `Avatar.Cabeza` 
        * `Avatar.LA`, `Avatar.BrazoIzq`
        * `Avatar.LE`, `Avatar.CodoIzq`
        * `Avatar.RA`, `Avatar.BrazoDer`
        * `Avatar.RE`, `Avatar.CodoDer`
        * `Avatar.Hip`, , `Avatar.Tail`, `Avatar.Cadera`, `Avatar.Rabo`
        * `Avatar.LL`, `Avatar.PiernaIzq`
        * `Avatar.LK`, `Avatar.RodillaIzq`
        * `Avatar.RL`, `Avatar.PiernaDer`
        * `Avatar.RK`, `Avatar.RodillaDer`
    * Example: `avatar.rotate(RA, 30);`
* See [script md00 examples](https://gist.github.com/albertochiwas)
* Test [Programmable Digital Puppets](http://podcast.itch.edu.mx/live-code) 
