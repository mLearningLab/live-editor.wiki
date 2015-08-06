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
* Wave animation:
    * `avatar.setWave(frames);`
    * `avatar.wave(); // inside draw function`
* To animate: `avatar.rotate(joint,degrees);`
    * Valid joint values are: 
        * `Avatar.Head`
        * `Avatar.LArm`
        * `Avatar.LElbow`
        * `Avatar.RArm`
        * `Avatar.RElbow`
        * `Avatar.Hip`
        * `Avatar.LLeg`
        * `Avatar.LKnee`
        * `Avatar.RLeg`
        * `Avatar.RKnee`
    * Example: `avatar.rotate(RArm, 30);`

### An Example (try out in avatar.html page)

    // DIGITAL PUPPETS IN KHAN ACADEMY
    var pt = new Avatar("panther");
    var sr = new Avatar("squirrel");
    pt.scale(0.5);
    sr.scale(0.1);
    sr.startWave(199);
    noCursor();
    var draw = function()
    {
        fill(127, 165, 176, 99);
        rect(0,0,400,400);
        sr.wave();
        sr.draw(90,mouseY+90);
        pt.rotate(Avatar.l_arm,   random(-5,5));
        pt.rotate(Avatar.l_elbow, random(-5,5));
        pt.rotate(Avatar.r_arm,   random(-5,5));
        pt.rotate(Avatar.r_elbow, random(-5,5));
        pt.rotate(Avatar.hip,     random(-5,5));
        pt.draw(mouseX,mouseY);
    };
