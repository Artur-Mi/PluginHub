# PluginHub (Artur-Mi)

A custom plugin hub for [Pulsar](https://github.com/SpaceGT/Pulsar), the Space Engineers 1 plugin loader.
It works like the official [PluginHub](https://github.com/StarCpt/PluginHub): each XML file in
`Plugins/` describes one plugin, and Pulsar downloads and compiles the plugin's source on the player's PC.

## Add this hub to Pulsar

**In game:** copy this line to the clipboard, start Pulsar with `-sources`, open **Sources** and add a
remote hub. Pulsar fills in the fields from the clipboard.

```
sehub/Artur-Mi/PluginHub/main
```

**By hand:** with the game closed, add this entry to `RemoteHubSources` in
`<Pulsar folder>\Interim\Sources\sources.xml` (or `Legacy\` if you run `Legacy.exe` or have no `Interim\` folder):

```xml
<RemoteHub>
  <Name>Artur-Mi/PluginHub</Name>
  <Repo>Artur-Mi/PluginHub</Repo>
  <Branch>main</Branch>
  <Enabled>true</Enabled>
  <Trusted>false</Trusted>
</RemoteHub>
```

## Add a plugin

1. Copy [`PluginTemplate.xml.txt`](PluginTemplate.xml.txt) to `Plugins/<PluginName>.xml`.
2. Fill it in: a new GUID for `Id` (never change it afterwards), the repo as `owner/repo` in `RepoId`,
   the folders to compile in `SourceDirectories`, and the full lowercase commit hash in `Commit`.
3. Set `Hidden` to `false` and push. Pulsar picks up the change the next time it checks the hub.

To release a new version, update `Commit` to the new commit hash.

> Pulsar reads **every** `.xml` file in this repository as a plugin entry, so keep only plugin manifests
> as `.xml` files. That is why the template ends in `.txt`.

Plugins run unsandboxed on the player's PC. Only list code you have read and trust.
