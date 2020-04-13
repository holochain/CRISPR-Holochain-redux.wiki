To effectively model a DNA we need to represent several types of entries and links that can be committed to a Holochain Source chain & DHT. 
The first to look at in Anchors. Anchors are a human readable and rememberable CAS address. Anchors are super useful because we can determine their CAS address from something we can understand which makes retrieving linked entries much simpler to code. An anchor has an anchor_type:String and anchor_text:String that we use to get the address via the AddressableContent crate like this:
Let's say the anchor_type is "list_notes" and the anchor_text is "draft" we could use the address determined like this
```rust
  let anchor_address = Anchor::new(anchor_type.clone(), Some(anchor_text.clone())).entry().address();
```
as the base of a ```hdk::get_links(&anchor_address,... ``` and return all the notes linked to the "list_notes",  "draft" anchor.
Anchors are also a bit "smart", the anchor above self linked to its parent called an Anchor Type which has 
```rust
   anchor_type="list_notes"
   anchor_text=""
```
which also self linked to the Root Anchor 
```rust
   anchor_type="holochain::root_anchor"
   anchor_text=""
```
Using the above technique we can do get_links and find all the Anchor Types and then all the Anchors and then all the entries linked to them.
In the Holochain-IDE DNA Modeller you can see how the anchor entries are linked
![](https://github.com/holochain/holochain-ide/blob/master/wiki/linked-anchors.png)
take a closer look and you can also see some of the entry! macro properties and the link! properties of from and link_type, it also shows the anchor_type and anchor_text and the link lines show the base, target and tag of the links.
The next one to look at is a typical entry. 
![](https://github.com/holochain/holochain-ide/blob/master/wiki/notes-app.png)
The entry type on the right is a note type in the notes zome thus called notes::note. You can see its entry definition name is notes::note and it is linked from a holochain::anchor with a link_type of note_link.
The next 2 fields are title and content which are the fields added by the developer and the main ones a person using the Notes app thinks about.
The next 4 fields are meta fields that aren't stored in the entry itself but are returned as part of any call for a Note. The id field is the address that was returned the first time you commit a new note. As you can see the list_notes anchor type was linked to that initial address and the link was tagged with the timestamp of the same entry. If the note is never updated the address field would always be the initial address and the updated_at would be the same as the creates_at.
If you're wondering why all this meta info it's because most client data systems need a constant id of the information so when you update and entry it knows which one to update in the UI. In particular we use GraphQL and Apollo Client a lot which needs an unchanging id.
Its really simple to do this, the get_links for list_notes returns the initial address, which we call id, and created_at is retrieved from the link tag. When the note is updated the id and created_at stay the same because the link is not touched and the address and timestamp are from the updated entry. These meta fields make it straight forward to write your GraphQL queries and mutations and have a nice clean note struct that only has the information.

One more useful type is the %agent_id, this one makes it possible to get all the notes for an agent or person. If you use your %agent_id as the `base` to link your link entries from, than you know that you will be one of the DHT authorities for the links and they'll be stored (and gossiped to you) locally, so you don't need to make network calls to remote nodes to retriever your lists of entries.

![](https://github.com/holochain/holochain-ide/blob/master/wiki/notes-app-list_agent_notes.png) 
Again an Anchor type of list_agents is linked to the %agent_id so we can find all the %agent_ids using the app, which is particularly useful for when we add a profile spec to DNA which enables us to ask our peers for some profile information such as an avatar and a handle which the notes app will use to show who wrote which note.