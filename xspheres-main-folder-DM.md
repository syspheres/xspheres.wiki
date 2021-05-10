/ folder wiki page developper manual
* Description : main folder of xspheres web portal

* Subfolder
  * [/data](https://github.com/syspheres/xspheres/wiki/xspheres-main-data-folder-DM) : Data shared for alls applications
  * [/controller](https://github.com/syspheres/xspheres/wiki/xspheres-main-controller-folder-DM) 
  * [/job](https://github.com/syspheres/xspheres/wiki/xspheres-main-job-folder-DM)
  * [/view](https://github.com/syspheres/xspheres/wiki/xspheres-main-view-folder-DM) 

* files
  * [main.js](#main.js)

#### main.js
* Description : main program access, node.js program.
* node_module :  
  * fs : for files access.  
  * vm : for ????
* Configuration :
  ###### server.properties :  
  * port http
  * port https
* variables 
  * Global variables
    * global.HomeDir : contains xspheres home folder.
* classs
  * Use
    * server = CServer : CServer class for xsphere web server management.

