

<details>
    <summary>1. Installing VSCode / IDE</summary>
    <br>
    How to Install and setup VSCode for use with Java
</details>

***
<details>
<summary>2. Installing Java 8</summary>
<br>
    How to Install Java 8
</details>

***
<details>
<summary>3. CDA Setup</summary>
<br>
    Fork, clone repository, setup project (workspaces)
</details>

***
<details>
<summary>4. Build and Review</summary>
<br>

Build your project with `./gradlew build`, check for styling errors with `./gradlew checkstyleMain`  

HINT: When checking style errors when looking for specific classes you are working on:  
Windows - `gradlew clean; gradlew checkstyleMain 2>&1 | findstr Office` -> Would show lines containing "Office"

</details>

***
<details>
<summary>5. Deploy and Test your Build</summary>
<br>

Migrate the .war file generated in `.\cwms-radar-api\cwms_radar_api\build\libs\cwms_radar_api-_version_-SNAPSHOT.war` to `district-data.war` and deploy it Confirm and Test
</details>

***
<details> 
<summary>6. Commit Changes</summary>
<br>


1. Navigate to your GitHub profile page for cwms-radar-api and perform a sync with the primary HEC repository.  

2. Commit your changes in your local repository, then sync them with your fork.   

3. Create a pull request (on your github profile page), add detailed comments about the changes you have made being mindful these will be emailed out once you create the PR.   
</details>
