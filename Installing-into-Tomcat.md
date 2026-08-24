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

## Setting up a script to update CDA to the latest (which is now using React)
1. Create a script in `/wm/<district>/wm_web/deploy_war` called `update_cda.sh`
2. Give the script execute permissions  as the cwp user with `chmod +x /wm/<district>/wm_web/deploy_war/update_cda.sh`
3. Paste the following into the script and save

NOTE: 
You can provide a release target with this script via argument. I.e.  
`update_cda.sh https://github.com/USACE/cwms-data-api/releases/download/2026.03.31/cwms-data-api-2026.03.31.war`  

**(You MUST update to java11 for this to work)**
Submit a ticket to IT for "Unix WEB" team to enable Java11 for tomcat on your T7 (Provide hostname). 

Update your CDA API keys if you were on a version older than May of 2026. 

```bash
#!/bin/bash
# Place script in /wm/<district>/wm_web/deploy_war/

# Make sure we are inside the deploy_war directory
cd $(dirname $(readlink -f "${BASH_SOURCE[0]}"))

# optional specific release target .war file URL as first argument
USER_WAR_URL="$1"

REPO_API_URL="https://api.github.com/repos/USACE/cwms-data-api/releases/latest"
DEPLOY_SCRIPT="./deploy_war.sh"

directory_name=$(echo "$(pwd)" | awk -F'/' '{print $3}')
war_path="${directory_name}-data"
war_file_name="${war_path}.war"
temp_war_file="temp_release.war"

# Optional first argument: explicit WAR download URL
if [[ -n "$USER_WAR_URL" ]]; then
    echo "Using user-specified WAR URL: $USER_WAR_URL"
    war_download_url="$USER_WAR_URL"
else
    echo "Fetching latest release information..."
    war_download_url=$(curl -s "$REPO_API_URL" | grep -i "browser_download_url" | sed -n 's/.*"browser_download_url": "\(.*\)".*/\1/p')
fi

# Check if the .war file URL was found
if [[ -z $war_download_url ]]; then
    echo "Error: Could not find the .war file URL."
    exit 1
fi

echo "Downloading .war file from: $war_download_url"
wget -O "$temp_war_file" "$war_download_url"

# Modify contents of WAR
work_dir="war_work_dir"
rm -rf "$work_dir"
mkdir "$work_dir"

echo "Unpacking WAR into $work_dir..."
unzip -q "$temp_war_file" -d "$work_dir"

echo "Replacing 'cwms-data' with '${war_path}' in index.html and assets/index-*.js..."

# index.html
if [ -f "$work_dir/index.html" ]; then
    tmp_file="$work_dir/index.html.tmp"
    sed "s/cwms-data/${war_path}/g" "$work_dir/index.html" > "$tmp_file" && mv "$tmp_file" "$work_dir/index.html"
fi

# assets/index-*.js
for js in "$work_dir"/assets/index-*.js; do
    [ -f "$js" ] || continue
    tmp_file="${js}.tmp"
    sed "s/cwms-data/${war_path}/g" "$js" > "$tmp_file" && mv "$tmp_file" "$js"
done

echo "Rebuilding WAR..."
(
    cd "$work_dir" || exit 1
    zip -qr "../$war_file_name" .
)

rm -rf "$work_dir" "$temp_war_file"
echo "Renamed .war file to $war_file_name"


if [[ -x $DEPLOY_SCRIPT ]]; then
    echo "Executing deployment script..."
    "$DEPLOY_SCRIPT" "$war_file_name"
else
    echo "Error: Deployment script $DEPLOY_SCRIPT is not executable."
    exit 1
fi

```  
4. Run the script with `./update_cda.sh`
5. Navigate to your internal CDA swagger page and confirm the version has updated. A gray box at the very top of the screen shows the version.

That's it! 

## NOTES: 
* If you would like to learn some quick tips here is a [10 minute video](https://youtu.be/ldiWDbewFSY?t=87) on how to use the Swagger UI.
* There are no CORS headers set
    * if you don't have Tomcat itself or another fronting proxy you can add the appropriate config to the [WEB-INF/web.xml](../blob/develop/cwms-data-api/src/main/webapp/WEB-INF/web.xml) inside the .war file. Don't extract, just open in 7ZIP.
* If you are NWO, this would be `nwdm-data.war` 

The minimum you need for CORS support is the following, but it's _highly_ recommended to change the asterisk (*) to a comma-delimited list of the appropriate origins your site requires.
```xml
    <filter>
        <filter-name>CorsFilter</filter-name>
        <filter-class>org.apache.catalina.filters.CorsFilter</filter-class>
        <init-param>
            <param-name>cors.allowed.origins</param-name>
            <param-value>*</param-value>
        </init-param>
        <init-param>
            <param-name>cors.support.credentials</param-name>
            <param-value>true</param-value>
        </init-param>
    </filter>
```

For systems with write access you will also need the CAC auth module and several configuration changes. Contact HEC.