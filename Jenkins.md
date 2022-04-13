Jenkins is a service that you can use for CI (continuous integration) and CD (continuous deployment) of projects.
**To get there, one has to download and install Jenkins--making sure that your path to your JKD 11 and your path to GIT are configured. 
**If you are using a local host, copy and paste http://localhost:8080 into the browser window and login.
**From there, you can configure, build, delete, track, and monitor project builds.

### To create a project:
Create a job -> * task or set of tasks
* 		Click on new item
* 		most common is a freestyle project
* 		pipeline - orchestrates activities - build -> notify ->
* 		multi-configuration project - tests software in different environments
* 		Folder - creates a container that stores nested items
* 		Multibranch Pipeline - Creates a set of pipeline projects

You can configure many things about the project, including who can work in Jenkins, manage build triggers, manage build environment, set labels that only build if the label is added to the configuration, connect to your GIT repository in GitHub, type code into a build prompt, and continuously alert stakeholders regarding the builds.

One learns about master slave architecture using Jenkins as a master project would trigger the slave project.

### Security in Jenkins
* -> Authorization - what level of access do you have
* -> Authentication - verify credentials
		
### Go into Configure Global Security
* -> Matrix-based security
* -> Can add users to different user roles
	Best practice
* -> Only give them access to what they need
*-> Do not give anyone but admins administrator privileges
*-> Investigate and give least privilege for role
1. Need to figure out what access they need
2. Make sure they have access to do what they need
3. Ex: if you don't want someone to build, you take away that access
->Role based strategy -> Manage and Assign Roles
	Create a role with all the privileges a employee (like dev) needs
	Assign a user to that role 

Pipelines can be created in Jenkins using the add new pipeline
* ->In that configuration, one can copy some script in the pipeline tab and build 
* ->From there, you can see the following stages:
* * ->Build
* * ->Test 
* * ->Deploy 



