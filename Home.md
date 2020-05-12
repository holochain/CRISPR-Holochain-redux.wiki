# Chimera
## Makes Holochain a breeze.

Run, compose and build Holochain apps, manage your personal information, see which apps are using your info whisper to your friends and invite them to apps. 
### Chimera
In Greek mythology, the Chimera was a creature composed of body parts from many other creatures. In biomimicry, we talk of a Chimera approach as a combination of different biomimetic designs into one application. Holochain is based on the ideas of biomimicry (DNA, Zomes, Cells etc) and composing your own Holochain experience from many other apps (parts). The app, Chimera, is an all in one Holochain experience designed to make it simple and fun to use Holochain Apps as well as compose your own from exisiting parts and build new ones by cloning existing parts.

If you cant find the feature you want to add you can use CRISPR to clone an. existing part into the one you want. Slice and dice DNA into whatever combinations you need. CRISPR is also a Holochain App and each project created runs its own separate DHT which gives you complete control over who can access the content of your projects using the permissions and validation features of Holochain. The IDE will also be making use of the git like source control features native to Holochain for teams to be able to work together using familiar branch and merge techniques.
### Launch Screen
![](https://github.com/holochain/CRISPR/blob/master/wiki/chimera-splash.png)
Get the latest news.
![](https://github.com/holochain/CRISPR/blob/master/wiki/news-rss.png)
### Apps Screen
See all the apps you have installed and can use with help on how to access them.
![](https://github.com/holochain/CRISPR/blob/master/wiki/apps-context-help.png)
### Kanban App
The Kanban with Tasks, shows you all of the Notes for each project with contextual help.
![](https://github.com/holochain/CRISPR/blob/master/wiki/kanban-help.png)
### Developer's Project Cards 
![](https://github.com/holochain/CRISPR/blob/master/wiki/projects-with-help.png)
Access the Notes and Tasks for the Part, Checkout what the part looks like by itself, work on the DNA, Socialise the part and event Clone it to make new DNA.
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
### Part UI Editor
When a part is cloned you get the UI piece too. The part editor has the ui running connected to the development DHT and a code editor. You can edit the UI code and see it updated immediately. makes it real fun to build.
![](https://github.com/holochain/CRISPR/blob/master/wiki/part-ui-editor.png)
### Add Workflow
![](https://github.com/holochain/holochain-ide/blob/master/wiki/notes-workflow.png)
### Add List By Agent
![](https://github.com/holochain/holochain-ide/blob/master/wiki/notes-agent.png)
### Project Notes
Click the note pad icon to see the notes (with tasks) board for the project.
![](https://github.com/holochain/CRISPR/blob/master/wiki/task-part-notes.png)
### Demo Mode
Click the Application icon to use your as you build it
![](https://github.com/holochain/CRISPR/blob/master/wiki/notes-app-dht-live.png)
### Publish will take you through the hApp Store. 
### Clone
Click clone to make your own DNA.
![](https://github.com/holochain/CRISPR/blob/master/wiki/clone-dialog.png)