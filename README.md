# Buffy UI Steam Public Assets
This folder is the static public asset pack for Steam Inventory item icons.
Upload this folder's contents to a public static host, such as GitHub Pages.
The item definition JSON expects these files at:
https://YOUR_GITHUB_USERNAME.github.io/buffy-ui-steam/items/<file>.png
After you know the real public URL, rebuild the upload JSON from the project root:
$env:STEAM_ASSET_BASE_URL = "https://YOUR_GITHUB_USERNAME.github.io/buffy-ui-steam"
node steamworks/inventory/build-theme-itemdefs.js
Then upload steamworks/inventory/buffy-theme-itemdefs.upload.json in Steamworks Inventory Service.
