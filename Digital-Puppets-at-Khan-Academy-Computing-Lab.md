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
* To draw: `avatar.draw(x,y);`
* To animate: `avatar.rotate(joint,degrees);`
    * Valid joint values are: 
        * `Avatar.head`
        * `Avatar.l_arm`
        * `Avatar.l_elbow`
        * `Avatar.r_arm`
        * `Avatar.r_elbow`
        * `Avatar.hip`
        * `Avatar.l_leg`
        * `Avatar.l_knee`
        * `Avatar.r_leg`
        * `Avatar.r_knee`
    * Example: `avatar.rotate(r_arm, 30);`

