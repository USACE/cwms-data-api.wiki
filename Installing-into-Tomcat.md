**NOTE:** This primarily concerns people with access to the CWMS database, unfortunately due to some other licensing issues (the JOOQ code gen) that's somewhat tricky, however we will likely split that portion out to provide access to the database itself for others to chomp on. For now this assumes you already have a database available.


## The name of the WAR matters.

|WAR name | Purpose |
|---------|---------|
|cwms-data.war|For our central system and some testing. The logic in ApiServlet.java will configure itself for access to all data.|
|`<district>`-data.war| where `<district>` is replaced with something like spk, swt, nwdm, etc|

It assumes there is a JNDI resource available called jdbc/CWMS3, and that the account presented has appropriate permissions for the office at hand. One of the above or "HQ" in the case of cwms-data.

## For the USACE T7 systems follow *these* steps:

1. Download the war from the [releases](https://github.com/USACE/cwms-data-api/releases)
2. Rename the war to `<DISTRICT>-data.war` (i.e. `swf-data.war`, this is important to keep it consistent across enterprise)
3. Using an SFTP client (WinSCP) copy the war to this directory `/wm/DISTRICT/wm_web/deploy_war` on your T7.
4. Open a putty/SSH client and navigate to the deploy directory with `cd /wm/DISTRICT/wm_web/deploy_war`  
5. In the terminal run `./deploy_war.sh <district>-data.war`
6. Wait 5-10 minutes
7. Navigate to your internal T7 cwms instance it would be something like `https://hostname:tomcatport/<DISTRICT>-data`
8. You should see a swagger page like [this national public page](https://cwms-data.usace.army.mil/cwms-data/swagger-ui.html), only, it's your internal instance!

If you would like to learn some quick tips here is a [10 minute video](https://youtu.be/ldiWDbewFSY?t=87) on how to use the Swagger UI.

That's it! 

NOTES: 
* There are no CORS headers set
    * if you don't have Tomcat itself or another fronting proxy you can add the appropriate config to the web.xml inside the .war file. Don't extract, just open in 7ZIP.


For systems with write access you will also need the CAC auth module and several configuration changes. Contact HEC.