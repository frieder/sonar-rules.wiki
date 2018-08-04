# Setup of custom SonarQube checks

Following is a brief overview of the steps involved to install and test the checks
available in this repository.

_This plugin will only work with SonarQube on-premise installations. SonarSource
support told me that - at least for now - they do not plan to support custom
plugins in their [sonarcloud.io](https://sonarcloud.io) offering._

#### Build and copy the plugin

First you need to build the plugin. A simple `mvn clean package` will do the job.
Once the plugin is build just copy it over to `$SONAR_HOME/extensions/plugins/`.
Once the plugin was copied (re-)start the SonarQube instance. Once SonarQube has 
started successfully head over to the marketplace section 
(`Administration - Marketplace`) and make sure your plugin shows up.

![alt text](assets/screen1.png "SonarQube Marketplace")

_The plugin has been tested with SonarQube 6.7.4 (CE) and 7.2.1 (CD/DE)._

#### Update the quality profile

Next go to `Quality Profiles` and make sure you have another quality profile besides the
default `Sonar way`. If there is none just copy the existing one and give it a new name.

![alt text](assets/screen2.png "SonarQube Quality Profile")

Next we take a shortcut and just mark this new profile the default for all projects.

![alt text](assets/screen3.png "SonarQube Quality Profile Default")

#### Activate custom rules

Now that we have set up a new quality profile we can start activating our custom rules
so they get included in the next code scan. Click on the `Activate More` button inside
the respective quality profile.

![alt text](assets/screen4.png "SonarQube Quality Profile Default")

In the next view one will see a ton of rules. The fastest way to find the new rules is
by either searching for their `Tag` (it is `npe` and `vavr`) or by setting the
`Available Since` date accordingly. Once the checks show up make sure ti `Activate` them. 

![alt text](assets/screen5.png "SonarQube Quality Profile Default")

Now you are done with the configuration of SonarQube itself. Time to check the new rules
with a project.

#### Scan a project

Next to the `java-checks` project is another submodule called `test-project`. This project
has a few classes that are in violation with our new rules. Once we run the sonar scan 
they will get picked up. Just go inside the test-project and run `mvn sonar:sonar`. It
will then connect with a local instance and run the scan.

_If you do not have SonarQube running locally on port 9000 then follow the
[instructions](https://docs.sonarqube.org/display/SCAN/Analyzing+with+SonarQube+Scanner+for+Maven) 
of the scanner plugin._

Next head over to the projects section of your SonarQube instance. It should list our
test-project with some metrics.

![alt text](assets/screen6.png "SonarQube Quality Profile Default")

When we check the detail view we can find our rules picking up on the violations ans show
warnings as defined.

![alt text](assets/screen7.png "SonarQube Quality Profile Default")
