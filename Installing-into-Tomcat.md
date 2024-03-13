**NOTE:** This primarily concerns people with access to the CWMS database, unfortunately due to some other licensing issues (the JOOQ code gen) that's somewhat tricky, however we will likely split that portion out to provide access to the database itself for others to chomp on. For now this assumes you already have a database available.


## The name of the WAR matters.

|WAR name | Purpose |
|---------|---------|
|cwms-data.war|For our central system and some testing. The logic in ApiServlet.java will configure itself for access to all data.|
|`<district>`-data.war| where `<district>` is replaced with something like spk, swt, nwdm, etc|

It assumes there is a JNDI resource available called jdbc/CWMS3, and that the account presented has appropriate permissions for the office at hand. One of the above or "HQ" in the case of cwms-data.

For the USACE T7 systems follow *these* steps:

1. Copy the war from the [releases](https://github.com/USACE/cwms-data-api/releases) you want to use with an SFTP client and place it on the filesystem with the deploy_war.sh script, making sure it has the right name. (This is in `/wm/DISTRICT/wm_web/deploy_war` )  
2. Navigate to the deploy directory with `cd /wm/DISTRICT/wm_web/deploy_war`  
2. In the terminal run `./deploy_war.sh <district>-data.war  

That's it! 

NOTES: 
* There are no CORS headers set
    * if you don't have Tomcat itself or another fronting proxy you can add the appropriate config to the web.xml inside the .war file. Don't extract, just open in 7ZIP.


For systems with write access you will also need the CAC auth module and several configuration changes. Contact HEC.