Being able to visualise the entry types, anchors and other entities that entries link from and to makes it much easier to understand what's happening in your DHT. The DNA Modeller is an svg surface that you can add entities to as you design your hApp. 
For the MVP Anchors are managed for you and not configurable.
![](https://github.com/holochain/holochain-ide/blob/master/wiki/modeller-with-tags.png)
If you click the Edit icon on the Note Entry type you can manage the fields in the type. Note that the list of fields on the Note entry type has id, created_at, address and updated_at, these are meta fields that each entry type has that you dont need to add.
![](https://github.com/holochain/holochain-ide/blob/master/wiki/EntryTypefields.png)
You can edit the field details, this will include the UI to go with it and maybe some field validation.
![](https://github.com/holochain/holochain-ide/blob/master/wiki/EntryTypeFields-Edit.png)
And you can add new fields
![](https://github.com/holochain/holochain-ide/blob/master/wiki/EntryTypeFields-Add.png)
One of the features that is not properly used in Holochain apps is the permissions, the IDE makes it easy to set who is allowed to do what in the DHT.
![](https://github.com/holochain/CRISPR/blob/master/wiki/permissions-screen.png)
![](https://github.com/holochain/CRISPR/blob/master/wiki/permissions-code.png)
Custom validation code is also supported that executes after the permissions are validated.
Once you have setup your fields and permissions the code for the DNA is ready and you can view the generated code and edit the validation code.
![](https://github.com/holochain/CRISPR/blob/master/wiki/validation-code.png)
And now that we have the code for the DNA we can choose hit the App button to go to the part UI editor with the part showing changes as you make them.
![](https://github.com/holochain/CRISPR/blob/master/wiki/part-ui-editor.png)