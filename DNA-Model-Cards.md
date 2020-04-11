To effectively model a DNA we need to represent several types of entries and links that can be committed to a Holochain Source chain & DHT. 
The first to look at in Anchors. Anchors are a human readable and rememberable CAS address. Anchors are super useful because we can determine their CAS address from something we can understand which makes retrieving linked entries much simpler to code. An anchor has an anchor_type:String and anchor_text:String that we use to get the address via the AddressableContent crate like this:
Let's say the anchor_type is "list_notes" and the anchor_text is "draft" we could use the address determined like this
```rust
  let anchor_address = Anchor::new(anchor_type.clone(), Some(anchor_text.clone())).entry().address();
```
as the base of a ```hdk::get_links(&anchor_address,... ``` and return all the notes linked to the "list_notes",  "draft" anchor.
Anchors are also a bit "smart", an anchor like the one above self links to its parent which has 
```rust
   anchor_type="list_notes"
   anchor_text=""
```
which then self links to the Root Anchor 
```rust
   anchor_type="holochain::root_anchor"
   anchor_text=""
```