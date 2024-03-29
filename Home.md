## Using the API

### File Structure

- `main.ts` - CLI entry point (uses API to download game files, then spawns the Java executable)
- `api.ts` - Interface to Mojang API (assets, libraries, game args)  
- `auth.ts` - Microsoft and Xbox authentication 
- `fabric.ts` - Fabric Meta API to download Fabric libraries
- `types.ts` - Types
- `util.ts` - Collection of utilities

---
Below are the steps needed to get the game running. As of now, the process includes a lot of manual steps.

### Download the version data
Using the `getVersionData` method of the API, this will give you all the necessary info to launch the game.
```javascript
import { getVersionData } from "./api.ts"; 
const versionData = await getVersionData("1.20.4");
```
The returned version data should be typed.

### Downloading Libraries
Iterate over the `libraries` field of the returned data. For each library, you need to pass it to the `fetchLibrary` function of the API, along with the root directory. This function downloads the library to a `libraries` directory in the root directory and returns the path that the file was downloaded to. Make sure to store those paths in a list.
```javascript
import { downloadLibrary } from "./api.ts";
const paths = [];
for (const library of versionData.libraries) {
  const path = await downloadLibrary(library, rootDirectory);
  paths.push(path);
}
```

**Downloading Fabric**  
If you want to download the Fabric mod loader, its a similar process to downloading the libraries.  
First, download the Fabric meta with the `getFabricMeta` function.  Then, iterate over the `libraries` field of the resulting JSON, and run the `fetchFabricLibrary` function (identical to `fetchLibrary`). You also need to store the resulting path in the same list as the other libraries.
```javascript
import { getFabricMeta, fetchFabricLibrary } from "./fabric.ts";
const paths = [];
const fabricMeta = await getFabricMeta("1.20.4");
for (const fabricLibrary of fabricMeta.libraries) {
  const path = await fetchFabricLibrary(fabricLibrary, rootDirectory);
  paths.push(path);
}
```

> [!IMPORTANT]
> The `fetchLibrary` and `fetchFabricLibrary` functions will only download the library if it does not already exist in the specified directory.

### Downloading Assets
First, you need the asset index. To get this, run the `getAndSaveAssetData` function, passing it the `assetIndex` field of your `versionData` and your root directory.

Then, iterate over the values `objects` field of the resulting data. For each asset, run the `fetchAsset` function, passing it and your root directory.
```javascript
import { getAndSaveAssetData, fetchAsset } from "./api.ts";

const assetData = await getAndSaveAssetData(versionData.assetIndex, rootDirectory);
for (const asset of Object.values(assetData) {
  await fetchAsset(asset, rootDirectory);
}
```

### Downloading Client
Now, you need to actually download the Minecraft client, which you can do using the `download` function of `util.ts`. The client download URL is at the `downloads.client.url` field in your `versionData`. Instead of putting the client in your root directory, you should put it in an instance directory for your Minecraft instance.
```javascript
import { download } from "./util.ts"
await download(versionData.downloads.client.url, `${instanceDir}/client.jar`);
```

### Getting authenticated
If you want to run the game in online mode, you also have to authenticate with Microsoft and Mojang. The `getAuthData` function of `auth.ts` allows you to get the username, UUID, and access token to start the game. You also need to give the function a path to where it should store auth data.
```javascript
const [accessToken, username, uuid] = await getAuthData();
```
> [!NOTE]
> This function spawns the default web browser to complete the Microsoft Oauth2 Flow.



### Launching the Game
Finally we can actually launch the game. It is also recommended that you now `cd` to the instance directory. First, create a `javaArgs` list to store Java arguments. The only thing you really need to put there is `-XstartOnFirstThread` if the target machine is running macOS.

Next, create a `gameArgs` list. Here is the full list of game arguments:
- `--version` - Can be left blank, but is required to be passed
- `--accessToken` - The access token from the previous step, leave blank if using offline mode
- `--assetsDir` - The path to the assets directory (`fetchAsset` downloads assets to a directory named... `assets` in the root directory)
- `--assetIndex` - The value at the field `assetIndex.id` in the version data.
- `--gameDir` - The instance directory
- `--uuid` - The UUID from the previous step, leave blank if using offline mode
- `--username` - The username from thr previous step, or a random username if using offline mode

You can now run the Java executable. If you used Fabric, you should use `fabricData.mainClass` as your main class instead of `versionData.mainclass`

```javascript
new Deno.Command("path/to/java/executable", { args: [...javaArgs, versionData.mainClass, ...gameArgs] }).spawn();
```