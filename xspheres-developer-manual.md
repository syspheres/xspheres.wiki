Welcome on developer manual

xspheres is built in NTIERS architecture<br>
**xspheres folder tree**
all applications folder contains 
* data layer : contains data, files, any type of format xml, json, txt,
* controller layer : contains program, classs, functions for read, search, write data.
* job layer : contains program, classs, functions for business code.
* view layer : contains program, classs, functions for user interface code


All applications, classs, functions can use program, classs, function of data, job, view controller of upper folder.<br>
xspheres is hierarchical structure, data, program, class, function in data, job, view, controller folder publish for lower folder.<br>

All applications are configurable, for configure application, they are accompanied by a properties file.<br>
the program properties file, is named with the same name as the program file with .type properties

Each folder contains readme.txt file.<br>
readme.txt files belong to developers.<br>
To the developer to add the comments they want.<br>

* The main xspheres folder contains access programs as well as data, job, view, shared controller folder for all applications.
  * [xspheres main folder Developer manual](https://github.com/syspheres/xspheres/wiki/xspheres-main-folder-DM)

#### node_module : <br>
  Each xspheres applications use module, this npm module are loaded in xspheres no_module folder
  * fs : use for command file access
  * vm : usr for ??????

#### globals variables : <br>
  Each xspheres application can use a global variable
  * global.HomeDir : contains the home folder of applications

#### category of applications : <br> 
  * [xspheres games folder developer manual](https://github.com/syspheres/xspheres/wiki/xspheres-games-folder-developer-manual)

 


