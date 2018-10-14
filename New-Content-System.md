XNA's existing content system doesn't suit our needs very well. We like text-based assets, unprocessed binary assets and the ability to pack our data into singular archives. The XNB system is basically the opposite of that in most ways.

The existing XNB system is [already documented](./XNA-Content-System:-The-Ultimate-Authoritarian-Bible-of-Everything), so we know what needs to be replicated. XNB is actually rather self-contained: all we need to do is make sure the asset data gets into the existing C# classes intact.

# Text-based assets
Text-based assets are cool because version control likes them and we don't need any specialised processing tools to use them (boo MGCB). If I want to add a new character type, all I have to do is crack open VSCode, and in about 10 lines I can have something up and running. It also makes adding new asset types easy on the code side: no need to worry about evil content pipeline projects as well as wanting to die and failing to properly reference MonoGame.Content.Pipeline.dll in a portable way. Just pass in the asset type and the xml path and we can parse it all at runtime. Easy.

# Unprocessed binary assets
The reasoning is basically the same as text-based assets. If artists or designers want to change things they don't need to use Visual Studio or the awful MonoGame Pipeline GUI tool. Just go from editor<->game. We can even easily support hot asset reloading, which is awesome for making small changes and comparing them in-game in an instant.

# Archives
This is more relevant to how we do things. Modding is an important part of our games, so we like to design our tools in ways that make it as easy for end users to add content to the game as it is for us. Archives are useful for this as it allows mod content to be distributed cleanly without cluttering user installs. 

As an extension of this, we use a Source Engine like mountable filesystem for loading mods, patches and DLC. We also support using loose file directories as in-development 'archives'. Most of these features would be painful to use with the existing XNB system (how do content references handle traversing the mounted packages??), and so we choose to implement everything ourselves. Science!