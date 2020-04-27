## Personas

A POC of the UI has been built https://github.com/holochain/personas-profiles-vue much of this can be used in the new version. 

## Profiles show on the app they're associated with
![](https://github.com/holochain/CRISPR/blob/master/wiki/Profiles-apps.png)

You can always get more info on any app by clicking its logo.
![](https://github.com/holochain/CRISPR/blob/master/wiki/chimera-part-detail.png)

And keep your personal information up to date
![](https://github.com/holochain/CRISPR/blob/master/wiki/chimera-part-persona.png)

Change your avatar
![](https://github.com/holochain/CRISPR/blob/master/wiki/change-avatar-1.png)
![](https://github.com/holochain/CRISPR/blob/master/wiki/change-avatar-2.png)
![](https://github.com/holochain/CRISPR/blob/master/wiki/change-avatar-3.png)
### Assumptions

1. Personas is a private DHT
    - Manage a hard membrane of trusted instances via deepkey RootKeySet for new agent key validation
        - VALIDATE New AgentPublicKey
        - Call DPKI functions to Deepkey and see if joining key is authorized: 
            - let joiner_pubkey = <new AgentPubKey>
            - let joiner_hash = hash(joiner_pubkey)
            - let pubkey_creator = get(joiner_hash).provenance
            - let joiner_keyset_root = get_keyset_root(pubkey_creator)
            - let Vec authorized_agents = get-links(joiner_keyset_root,"agent")
            - if joiner_pubkey is in authorized_agents Vec, then OK() else err()
    - Data can be created/edited from any of your nodes
    - Bridge locally to your other apps for them to access data
2. Push notification of profile change to bridged apps for saved/cached data when a mapped field is changed 
    - When we save a profile mapping, we know what DNAs can access which fields
    - Use link contracts to identify which data is stored/cached within the other DNA, and which is retrieved from PP
    - Eg, in Peer Chat, avatar and handle are stored in the Peer Chat DNA, these would need to be updated when either the Propfile map is changed or the Persona field value is changed.
3. Need to message piggybacking on systems notifications app (We can't communicate with other agents via app)
    - Notification system is for system level notices (like DHT conflicts). 
    - Because it can send/cache/queue messages for people, we could piggyback for push updates
    - We can also piggy back for address book shares (like: "Here's my vcard.")
4. Each persona can have a language translation, ie English, German etc.
5. When a hApp DNA is updated to a new DNA the upgrade process calls the Personas hApp to update the link to the Profile for the hApp.

> [OAuth 2.0 Standard "claims" or Field Names](https://openid.net/specs/openid-connect-core-1_0.html#StandardClaims)
  [Nice OAuth Primer](https://developer.okta.com/blog/2017/07/25/oidc-primer-part-1) and [Reference doc](https://developer.okta.com/docs/reference/api/oidc/#scopes)
  [Linked Open Vocabs](!https://lov.linkeddata.es/dataset/lov/)
  
  > OAuth Server is another Profile. 
  
  
### Why use the Personas & Profiles hApp?

Most hApps are going to need some information about the person using it. Eg: The Basic Chat hApp needs your handle and avatar so others using the hApp can see who they are chatting to. To gather this information the Basic Chat hApp asks you to fill out a registration or profile form. To make sure you never have to type in duplicate information into any hApp profile this form will auto fill any fields it can match with existing information you have entered into previous profiles. You can of course select other information or add new information, you're in control not the hApp.

Profiles never store the actual information, they store a mapping to that info that you keep in a **Persona**. Eg for the Basic Chat that wants your handle and avatar the profile stores a mapping like **Personal - Avatar** for Avatar and **Personal - Handle** for Handle , the actual information is stored in your **Personal** persona that has fields **Avatar** and **Handle**.

Updating information in a Persona, such as your address, also keeps the profile up to date so you only have to update once and all the hApps using that info get your up to date address. 

Many hApp profiles are going to need the same fields such as **Name**, **Avatar**, **Address** etc. If the hApp profiles are using common field names, profiles will be auto-filled which is convenient for the people who have been asked to fill out the profile. This list of common fields is stored in a global DHT and used in both Profiles and Personas. A **Profile Designer** hApp for developers makes it simple to create a **Profile Spec** for their hApp.

In many cases the profile will need a field that is not in the curated list so the profile designer hApp can also add custom fields.

A field has the name of the field such as Avatar, the type such as thumbnail for an avatar and a set of language variants such as English, German or Spanish.

#### Agent centric personal information
One of the great things about Agent centricity is making hApps that let the person using it decide how they want to use it. In the P&P hApp a person could use it and never actually fill out a profile, they may just use it to manage their personas. Or they may never look at their personas and only ever fill out profiles, or they may get right into it and move fields around from one persona to another to keep their information really well organised. 

**Actions a person can do:**

- Create a new persona
    - Title
    - Image
- Remove a persona
- Update a persona title or image
- Add fields to a persona
- Add custom fields
- Update information in a field
- Remove a field from persona
- Move a field to another persona








### Entry structures
#### Curated Fields: Source - Managed DHT
```jsx
anchor(type:"Field", text:"") --> 
    anchor(type:"Field", text: "name") -->
        link(type:"anchor-link", tag: "type") --> entry("String")
        link(type:"anchor-link", tag: "ui") --> entry("textfield")
    anchor(type:"Languages", text: "name") -->
        link(type:"anchor-link", tag: "en") --> entry("Full Name")
        link(type:"anchor-link", tag: "es") --> entry("Nombre Completo")
    anchor(type:"Field", text: "preferred_username") -->
        link(type:"anchor-link", tag: "type") --> entry("String")
        link(type:"anchor-link", tag: "ui") --> entry("textfield")
    anchor(type:"Languages", text: "preferred_username") -->
        link(type:"anchor-link", tag: "en") --> entry("Handle")
        link(type:"anchor-link", tag: "es") --> entry("Nombre de Usuario Preferido")
    anchor(type:"Field", text: "avatar") -->
        link(type:"anchor-link", tag: "type") --> entry("String")
        link(type:"anchor-link", tag: "ui") --> entry("thumbnail")
    anchor(type:"Languages", text: "avatar") -->
        link(type:"anchor-link", tag: "en") --> entry("Preferred User Name")
        link(type:"anchor-link", tag: "es") --> entry("Nombre de Usuario Preferido")
```

Custom Fields: Source - CustomFields from a Profile or added by the Agent


#### Custom Profile fields

```jsx
anchor(type:"Field", text:"") --> 
    anchor(type:"Field", text: "Cat's Name") -->
        link(type:"anchor-link", tag: "type") --> entry("String")
        link(type:"anchor-link", tag: "ui") --> entry("textfield")
    anchor(type:"Languages", text: "Cat's Name") -->
        link(type:"anchor-link", tag: "en") --> entry("Cat's Name")
        link(type:"anchor-link", tag: "es") --> entry("Nombre de Gatos")
    anchor(type:"Field", text: "Cat's History") -->
        link(type:"anchor-link", tag: "type") --> entry("String")
        link(type:"anchor-link", tag: "ui") --> entry("textarea")
    anchor(type:"Languages", text: "Cat's History") -->
        link(type:"anchor-link", tag: "en") --> entry("Cat's History")
        link(type:"anchor-link", tag: "es") --> entry("Historia de los Gatos")
```

**Get Fields** is a union of all Field sources. Initially a Managed DHT and P&P custom fields.

### Persona Entries:
```jsx
anchor(type: "Persona", text: "") -->
    anchor(type: "Persona", text: "Personal") --> 
        [link(type:"anchor-link", tag: "field")] --> entry("preferred_username")
        [link(type:"anchor-link", tag: "preferred_username")] --> entry("@philt3r")
        [link(type:"anchor-link", tag: "field")] --> entry("name")
        [link(type:"anchor-link", tag: "name")] --> entry("Phil Beadle")
        [link(type:"anchor-link", tag: "field")] --> entry("avatar")
        [link(type:"anchor-link", tag: "avatar")]  --> entry("Base64")]
        [link(type:"anchor-link", tag: "field")] --> entry("Cat's Name")
        [link(type:"anchor-link", tag: "Cat's Name")]  --> entry("Mr Serious")]

    anchor(type: "Persona", text: "Work") --> 
        [link(type:"anchor-link", tag: "field")] --> entry("preferred_username")
        [link(type:"anchor-link", tag: "preferred_username")] --> entry("philip.beadle")
        [link(type:"anchor-link", tag: "field")] --> entry("name")
        [link(type:"anchor-link", tag: "name")] --> entry("Philip Beadle")
        [link(type:"anchor-link", tag: "field")] --> entry("avatar")
        [link(type:"anchor-link", tag: "avatar")]  --> entry("Base64")]
```

### Profile Spec

Creating a profile spec is similar to creating a persona, you simply add the fields you want in the profile. The main difference is that as the hApp developer and profile designer you need to explain to the person filling out the profile for your hApp why you want their information and how you are going to use it.
Using the Profile Spec Builder anyone can design a new Profile Spec which can be used in a hApp as a Profile or in the Website Builder.

```json
{
    "AuthorizedApp":"<DNAhash>",
    "hAppName": "<hAppName>", //from .dna.json name field
    "CustomFields": [{
        "Field-Name": "Cat's Name",
        "Field-Type": "textfield",
        "link-contract": "persist",
        "Languages":[{"en": "Cat's Name"},{"es": "Nombre de Gatos"}]
        },{
        "Field-Name": "Cat's History",
        "Field-Type": "textarea",
        "link-contract": "persist",
        "Languages": [{"en": "Cat's History"},{"es": "Historia de los Gatos"}]
        }
    ],
    "ProfileSpec":[{
        "Field-Name": "preferred_username",
        "link-contract": "persist",
        "description": "How you are referenced in chat"
        },{
        "Field-Name": "avatar",
        "link-contract": "persist",
        "description": "The thumbnail that will show in the chat message feed and members list for others to see"
        },{
        "Field-Name": "Cat's Name",
        "link-contract": "request",
        "description": "Your cats name"
        },{
        "Field-Name": "Cat's History",
        "link-contract": "request",
        "description": "Your cats history"}
    ]
}
```
When a hApp registers a new profile with your P&P hApp 

When a person saves their profile info and theres a new field that they didn't select such as Cats name add it to their first Persona. When a Persona field is moved to another persona Mappings are updated. If a profile value is stored in the hApp DHT, bridge and update it.


Profile Entry Structure:

```jsx
anchor(type: "Profile", text: "<hAppName>") --> 
    link(type:"anchor_link", tag: "field") --> anchor(type: "Field", text: "preferred_username") --> 
        link(type:"anchor_link", tag: "link-contract") --> entry("request")
        link(type:"anchor_link", tag: "description") --> entry("How you are referenced in chat")
        link(type:"anchor_link", tag: "mapping") --> entry({"persona":"Personal", "tag":"preferred_username"})
    link(type:"anchor_link", tag: "field") --> anchor(type: "Field", text: "avatar") --> 
        link(type:"anchor_link", tag: "link-contract") --> entry("request")
        link(type:"anchor_link", tag: "description") --> entry("The thumbnail that will show in the chat message feed and members list for others to see")
        link(type:"anchor_link", tag: "mapping") --> entry({"persona":"Holochain", "tag":"avatar"})
    link(type:"anchor_link", tag: "field") --> anchor(type: "Field", text: "Cat's Name") --> 
        link(type:"anchor_link", tag: "link-contract") --> entry("request")
        link(type:"anchor_link", tag: "description") --> entry("Your cat's name")
        link(type:"anchor_link", tag: "mapping") --> entry({"persona":"Personal", "tag":"Cat's Name"})
    link(type:"anchor_link", tag: "field") --> anchor(type: "Field", text: "Cat's History") --> 
        link(type:"anchor_link", tag: "link-contract") --> entry("persist")
        link(type:"anchor_link", tag: "description") --> entry("Your cat's history")
        link(type:"anchor_link", tag: "value") --> entry("Mr Serious")
```

