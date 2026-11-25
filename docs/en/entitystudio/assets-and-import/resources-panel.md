# The Resources Panel

The **Resources** panel, at the bottom of the editor, holds your assets: one page per type, and on each page the folders that hold that type.

<figure>
<img src="/assets/entitystudio/assets/resources-panel-numbered.webp" alt="The Resources panel on the Animation Clip page, its parts numbered">
</figure>

| # | Part | Use it to |
| --- | --- | --- |
| 1 | Pages | Pick a type. Animation, Physics, Input, Gameplay Abilities, AI and Scripts are groups: click one, then a page in it |
| 2 | Folders | Pick which folder of this type to show |
| 3 | Search and tiles | Find an asset by name, sort, and work with the assets |
| 4 | Path | See the file of the selected asset |

## Finding an Asset

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/assets/panel-browse.webp" style="width: 100%">
<source src="/assets/entitystudio/assets/panel-browse.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/assets/panel-browse.en.vtt" srclang="en" label="English" default>
<track kind="captions" src="/assets/entitystudio/assets/panel-browse.zh.vtt" srclang="zh" label="中文">
</video>
</figure>

1. Open the page of the type, through its group if it has one.
2. Pick a folder. A page opens on **built-in**; your own assets are in **global** or in folders you added.
3. Type in the search box to filter the folder by name. The button beside it sorts by name, date or size.

Right-click the strip of pages to move it, hide pages you never use, or fit it on one line.

## Your Own Folders

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/assets/panel-folders.webp" style="width: 100%">
<source src="/assets/entitystudio/assets/panel-folders.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/assets/panel-folders.en.vtt" srclang="en" label="English" default>
<track kind="captions" src="/assets/entitystudio/assets/panel-folders.zh.vtt" srclang="zh" label="中文">
</video>
</figure>

1. Right-click the list of folders → **New** → **file**.
2. Pick a folder under `ldlib2/assets` and click **Confirm**. Make it first, in your file manager or in the Assets tab, if it does not exist yet.

The folder is now listed on that page, and its assets show in every picker. Add it to each page whose type you keep there. A folder that is not listed still works: assets in it are found by their path, they just do not show in the panel.

## Working with Assets

<figure>
<img src="/assets/entitystudio/assets/tile-menu.webp" alt="The right-click menu of an asset">
</figure>

| To | Do |
| --- | --- |
| Make a new one | Right-click empty space → **Add a New Resource** |
| Edit it | Double-click it, or right-click → **Edit** |
| Rename it | Right-click → **Rename**, type, **Enter** |
| Copy it to another folder | Right-click → **Copy**, pick the folder and a name |
| Copy its path | Right-click → **Copy Path** |
| Delete it | Right-click → **Remove** |
| Use it | Drag it onto a row of the Inspector |

Some types add their own entries: **Import Model...** on Source Model, **Create Editable Copy** on clips.

## The Assets Tab

<figure>
<img src="/assets/entitystudio/assets/assets-tab.webp" alt="The Assets tab, showing the prefabs folder">
</figure>

The first tab of Resources, the folder icon, shows your files as they are on disk: folders on the left, their files on the right. Use it to make folders, move files, and reach files no page lists. Right-click a folder → **Use As Resource Provider** to list it on the page of its type. Files dropped here from your file manager can be copied in, or imported.

## Asset Rows in the Inspector

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/assets/asset-row.webp" style="width: 100%">
<source src="/assets/entitystudio/assets/asset-row.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/assets/asset-row.en.vtt" srclang="en" label="English" default>
<track kind="captions" src="/assets/entitystudio/assets/asset-row.zh.vtt" srclang="zh" label="中文">
</video>
</figure>

A setting that takes an asset, such as a renderer's **Material 0**, is an asset row.

| To | Do |
| --- | --- |
| Pick an asset | Click the row: the picker searches every folder |
| Clear it | **None** in the picker, or right-click the row → **None** |
| Set it from Resources | Drag a tile onto the row |
| Find the asset it uses | The folder button at its right end opens the file in the Assets tab |
| Copy it to another row | Right-click → copy, then right-click the other row → paste |
