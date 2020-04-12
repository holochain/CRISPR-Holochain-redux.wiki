Holochain IDE
Dna Zome Modeller.
The Zome Modeller allows you to experiment with different models of your entry types and links. These screen shots show 3 models fore the Notes App that we will build. You can also see that the zome functions on the entry type are listed with a button to open a code viewer to see what code will be used in the build step later.
![](https://github.com/holochain/holochain-ide/blob/master/wiki/functions%20on%20card.png)
![](https://github.com/holochain/holochain-ide/blob/master/wiki/fucntion%20code%20viewer.png)
![](https://github.com/holochain/holochain-ide/blob/master/wiki/zome-model-2.png)
![](https://github.com/holochain/holochain-ide/blob/master/wiki/zome-model-3.png)

For the first part of the MVP which is to build the Notes hApp, the information stored by the Holochain-IDE will be in a json file with the entry type stored as a json schema. Once we have done that then the info for each project will be a DNA as well. We can use git to manage this data until we have it in Holochain.

```js
{
        id: 'Qmmorehas444',
        name: 'Notes',
        anchors: [
          {
            name: '',
            type: 'list_notes',
            text: '',
            links: []
          }
        ],
        entryTypes: [
          {
            name: 'NoteId',
            fields: [
              {
                id: 'Qm11',
                fieldName: 'initial_entry_address',
                fieldType: 'String'
              },
              {
                id: 'Qm12',
                fieldName: 'initial_entry_created_at',
                fieldType: 'Iso8601'
              }
            ],
            links: [
              {
                direction: 'from',
                entityType: 'anchor',
                entityName: 'NotesListNotes',
                type: 'notes'
              }
            ]
          },
          {
            name: 'NoteEntry',
            update: true,
            delete: true,
            fields: [
              {
                id: 'Qm1333',
                fieldName: 'title',
                fieldType: 'String'
              },
              {
                id: 'Qm2',
                fieldName: 'content',
                fieldType: 'String'
              }
            ],
            links: [
              {
                direction: 'from',
                entityType: 'entryType',
                entityName: 'NoteId',
                type: 'entry'
              }
            ],
            permissionRules: {
              validateEntryCreate: '',
              validateEntryModify: '',
              validateEntryDelete: '',
              validateLinkAdd: '',
              validateLinkRemove: ''
            },
            testData: {
              create: { title: 'Note 1 title', content: 'Note 1 content' },
              update: [
                { title: 'Updated Note 1 title', content: 'Updated Note 1 content' },
                { title: 'Updated Again Note 1 title', content: 'Updated Again Note 1 content' }
              ],
              list: [
                { title: 'Note 1 title', content: 'Note 1 content' },
                { title: 'Note 2 title', content: 'Note 2 content' },
                { title: 'Note 3 title', content: 'Note 3 content' },
                { title: 'Note 4 title', content: 'Note 4 content' }
              ]
            }
          }
        ],
        profileSpecs: []
      }
```