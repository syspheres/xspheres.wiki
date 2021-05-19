/ folder wiki page developper manual<br>
return to [xspheres developer manual](https://github.com/syspheres/xspheres/wiki/xspheres-developer-manual)

* Description : main folder of xspheres web portal

**Subfolder**
#### [/data](https://github.com/syspheres/xspheres/wiki/xspheres-main-data-folder) : Data shared for alls applications
#### [/controller](https://github.com/syspheres/xspheres/wiki/xspheres-main-controller-folder) 
#### [/job](https://github.com/syspheres/xspheres/wiki/xspheres-main-job-folder)
#### [/view](https://github.com/syspheres/xspheres/wiki/xspheres-main-view-folder) : Program, class, function IHM interface

**Files**
#### main.js
* Description : main program access, node.js program.
* node_module :  
  * fs : for files access.  
  * vm : for ????
  * express : for web server
* Configuration :
  ###### server.properties :  
  * port http
  * port https
* variables 
  * Global variables
    * global.HomeDir : contains xspheres home folder.
* implemented classs
  * CServer : CServer class for xsphere web server management, declare in #### [/view/CServer.js](https://github.com/syspheres/xspheres/wiki/xspheres-main-view-folder#CServer.js)

