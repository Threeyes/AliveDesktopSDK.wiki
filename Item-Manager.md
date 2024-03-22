# Item Manager
Click the top menu button `Alive Desktop/Item Manager` to open the `Item Manager` window. Here, you can manage information for all your items. It has the following panels:

## Create Panel
In the `New Item Name` textfield, type the name of the new item, and then click the `Create` button. The program will create a folder with the same name in the `Assets/Items` directory to store resources related to the item.

![image](https://github.com/Threeyes/AliveDesktopSDK/wiki/images/180025100-44118db6-1425-41ae-b7f1-bf059da3dd85.png)

## Info Panel
This panel is used to set item information. Make sure all these details are well-configured so that users can better understand your item.

![image](https://github.com/Threeyes/AliveDesktopSDK/wiki/images/180029386-4e7329df-a3fa-45a6-bc80-fe8990ac0961.png)

### Note

Item Root Directory:
* During packaging, only the contents of this folder can be exported. Therefore, all custom resources used by the item should be placed within this folder (such as models, textures, scripts, etc.), otherwise these resources won't be exported.
* Items can use resources provided by Unity or the package, as well as resources from [third-party plugins](Third-party) referenced by this SDK.

Item Name:
* Cannot be empty.
* Cannot start with a space.
* Cannot contain any invalid filename characters.

Item Preview Image:
* The preview image must be set for successful packaging.
* If the chosen preview image is stored outside the project folder, it will be cloned into the `[Item Root Directory]/Datas` folder.
* You can create a screenshot by clicking the `Create Screenshot` button or use tools like [ShareX](https://store.steampowered.com/app/400040/ShareX/) or [Captura](https://github.com/MathewSachin/Captura) to record a GIF file.
* Preview images support only lowercase file extensions such as jpg, jpeg, png, and gif.
* File size should not exceed 1024KB; you can use the [ezgif.com](https://ezgif.com/optimize) website to compress GIF files for free.

Item Type:
* When the type is set to "Scene," the item must have a specific Scene file for packaging, and the `Create Scene` button below will be active.

## Edit Panel
This panel is used for [editing items](3.-Edit-item).

![image](https://github.com/Threeyes/AliveDesktopSDK/wiki/images/180031299-77fb1a10-279e-42df-acb0-32df06202d9a.png)

## Build Panel
This panel is used for [building items](4.-Build-item).

![image](https://github.com/Threeyes/AliveDesktopSDK/wiki/images/180031794-ae95fe93-6efa-49a9-8c3a-cd78f3bffd3a.png)

## Upload Panel
This panel is used for [uploading items](5.-Upload-item) to the Workshop.

![image](https://github.com/Threeyes/AliveDesktopSDK/wiki/images/180032147-080491a1-7298-40a2-8c75-6fda4b6581d8.png)