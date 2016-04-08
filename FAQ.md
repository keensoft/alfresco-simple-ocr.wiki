## I've installed Alfresco in Linux by using the wizard and OCR software does not work properly

*Solution provided by [jk-ots](https://github.com/jk-ots)*

If you are running into these troubles reg. dependencies between any "external" software called and Alfresco, and you are not able or willing to install from scratch, you can isolate the call from alfresco to the external package by using a script, but spawn a new user-session from within the script, which has the correct initialization for the external software. 

So you can check and setup the external package independently from Alfresco and then just call it via script as if you would do from a normal command line.

You simply do that by building a script like this:

```bash
#!/bin/bash
/bin/su -l -c "/comand2execute -options $@"
````
This is in case you use root as user. Otherwise you have to specify the user you want to spawn the session for (after /bin/su -l) and if you are running alfresco not as root you have to ensure that the credentials are specified, encrypted or not necessary - as you like.

Don't forget $@ at the end because here all params are forwarded coming from the caller (i. e. further options, source and destination file).

I would recommend to specify all your options in this script and NOT in the ```alfresco-global.properties``` of this add-on, because
* you only have one place where you specify them
* you can change the call to the external software without restarting alfresco :-)