Welcome on developer manual

xspheres is developed with node.js version 14.16.1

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

#### folder :  
  xspheres category folders. 
  * [xspheres main folder Developer manual](https://github.com/syspheres/xspheres/wiki/xspheres-main-folder)
  * [xspheres games folder developer manual](https://github.com/syspheres/xspheres/wiki/xspheres-games-folder-developer-manual)

#### node_module :  
  Each xspheres applications use module, this npm module are loaded in xspheres node_module folder
  this module ared loaded by npm install
  * fs : use for command file access
  * vm : use for execute javascript in virtual machine
  * express : use for seb server xspheres
  * http : use for http express server
  * https : use for https express server

#### globals variables :  
  Each xspheres application can use a global variable
  * global.HomeDir : contains the home folder of applications



***
### Last development.


 


