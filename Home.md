# CRISPR
## Makes building Holochain Applications a breeze.

### Chimera
In Greek mythology, the Chimera was a creature composed of body parts from many other creatures. In biomimicry, we talk of a Chimera approach as a combination of different biomimetic designs into one application.

CRISPR makes it easy to start a new hApp or build your own experience from existing features with all the configuration and set up done for you. Slice and dice DNA into whatever combinations you need. CRISPR is also a Holochain App and each project created runs its own separate DHT which gives you complete control over who can access the content of your projects using the permissions and validation features of Holochain. The IDE will also be making use of the git like source control features native to Holochain for teams to be able to work together using familiar branch and merge techniques.
### Developer's Project Cards 
![](https://github.com/holochain/CRISPR/blob/master/wiki/crispr-projects-friends-presence.png)
"{}" takes you to the DNA Modeller.
### DNA Modeller
![](https://github.com/holochain/CRISPR/blob/master/wiki/dna-modeller-2.png)
Where you can see all the properties and links of the entry types in your DNA. Plus you can see the code for each function including its permissions validation code.
### Entry Type Card
![](https://github.com/holochain/holochain-ide/blob/master/wiki/entry-type-card-permission-key.png)
### Entry Type Function Code Viewer
![](https://github.com/holochain/holochain-ide/blob/master/wiki/tree-with-code-2.png)
### Generated File Code Viewers
Every file in the generated Holochain App is available to view so you can see exactly what is going on.
![](https://github.com/holochain/holochain-ide/blob/master/wiki/code-viewer.png)
You can include as many versions of your zome models as you like and choose which ones are part of the built DNA making testing out ideas, such as adding workflow or listing by Agent, and performance testing a simple part of your process.
### Permissions
You can set who can create (roles based coming soon), update and delete the entry.
![](https://github.com/holochain/holochain-ide/blob/master/wiki/premission-remove-delete-model.png)
Notice in the image above Delete has Remove selected and no longer shows in the model.
Selecting Remove on either Update or Delete also removes that function from the lib.rs, handlers.rs & tests for the entry type.
![](https://github.com/holochain/holochain-ide/blob/master/wiki/premission-remove-delete-lib.png)
![](https://github.com/holochain/holochain-ide/blob/master/wiki/premission-remove-delete-handler.png)
![](https://github.com/holochain/holochain-ide/blob/master/wiki/entry-type-test-code-permission-specific.png)
and functions that have been removed return an error in their validation to ensure no hacked entries will be validated in the DHT.
![](https://github.com/holochain/holochain-ide/blob/master/wiki/permissions-error-for-removed-function.png)
### Write project to disk 
Press the Application Export button to write all the project files to disk ready to compile, test and run.
![](https://github.com/holochain/holochain-ide/blob/master/wiki/write-files-to-disk.png)
Now you can make changes and rewrite in a matter of monents.
### Add Workflow
![](https://github.com/holochain/holochain-ide/blob/master/wiki/notes-workflow.png)
### Add List By Agent
![](https://github.com/holochain/holochain-ide/blob/master/wiki/notes-agent.png)
"Demo" writes all the code to disk, builds the UI and DNA, configures the DHT and runs the DHT with demo data added, making for an impressive demo of the app.
### Project Notes
Click the note pad icon to see the notes board for the project.
![](https://github.com/holochain/CRISPR/blob/master/wiki/notes-app-dht-live.png)
### Demo Mode
Click the Application icon to use your as you build it
![](https://github.com/holochain/CRISPR/blob/master/wiki/notes-app-dht-live.png)

"Publish" will take you through the hApp Store. 
"Holochain Modules" in the task bar takes you to a list of "modules" you can add to your hApp. These are built hApps that you can add to your hApp for extra functionality. 
### Modules
![](https://github.com/holochain/holochain-ide/blob/master/wiki/Modules.png)