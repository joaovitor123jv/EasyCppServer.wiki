Lets start!

I'll be using Arch Linux in the examples, but those commands can run on mostly debian based distributions.

First of All, clone this repository on your local machine, downloading the ".zip" file from [Download the .zip file](https://github.com/joaovitor123jv/EasyCppServer/archive/master.zip) and extrating it **or** using git tool (I'll explain how to do it below).


* Clone the repository (using git, you must have it installed in your system in order to use it):
     * `$ git clone https://github.com/joaovitor123jv/EasyCppServer.git`
* Change the working directory to the created folder:
     * `$ cd EasyCppServer`
* There is a File, src/main.cpp that contains the base code to start developing the server, lets compile it:
     * `$ make`
* Ok, if all gone well, there will be a output, like it:
     * > Removing file from before building  
       > Generating Connection.o   
       > Generating Server.o   
       > Building main file main.cpp   
       > Build with success
* So, that's it, you can now run the server
     * `./server`
* Edit the src/main.cpp code, to create your own server.


Ps: The default src/main.cpp file, start listening in port 8450
this can be edited in src/main.cpp file, changing the number of-> `server.open(8450);`