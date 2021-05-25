xsphere /view folder wiki page<br>
[return to main folder developer manual](https://github.com/syspheres/xspheres/wiki/xspheres-main-folder)

**Files** :  
> /view/CServer.js
> > * Description : program CServer class<br>
> > * Require Module : 
> >   * express module : for declare express server
> >   * fs module : for use a fs command
> >   * http module : for a http methode on express server
> >   * https module : for a https method on express server
> > * Configuration : Files /view/CServer.properties :<br>
> >   * port http<br>
> >   * port https<br>  
> > * Class : CServer
> >   * Class Variable : 
> >     * Express : Express module instance
> >     * HttpPort : Http Port Number
> >     * HttspPort : Https Port Number
> >     * PrivateKey: Private key for https access
> >     * Certificate: Certificate for https access
> >   * Methodes : 
> >     * Open : listen, and get express function






