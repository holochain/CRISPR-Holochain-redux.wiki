### CRISPR for Holochain DNA
This is how I built tasks.
1. Clone: the Notes DNA
![](https://github.com/holochain/CRISPR/blob/master/wiki/Clone-1.png)
1. Rearrange: in to Tasks DNA
![](https://github.com/holochain/CRISPR/blob/master/wiki/Clone-2.png)
  - Set the list of properties, title, done etc
  - Specify what the entries link from - note::id
3. Identify: the DNA - 
  - Get the built hash of the dna
  - Use it as the conductor instance id in tests and zome calls
4. Socialise: the DNA
  - Invite agent to use new feature
5. Personalise: the DNA by running your own DHT using your AgentId as the seed for the new DHT.
6. Refactor: by editing the DNA Model