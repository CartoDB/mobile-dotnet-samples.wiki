# Getting started with Xamarin

This is a basic guide on how to get started with CARTO Mobile SDK in Xamarin. It's made a common use-case: you have some map-based that you want to visualize on a mobile map, and possibly in web as well. Then you may want to add some interactions with your map view.

**Table of contents**  

1. Uploading your data to carto.com, create a map visualization (optional)  
2. Creating a license key for your app in carto.com key management  
  * Android  
  * iOS  
1. Creating a minimal mobile app  
1. Adding Carto Mobile SDK for Xamarin package  
4. Adding CARTO MapView to your app  
  * Android  
  * iOS  

## 1. Uploading your data to carto.com
* Open http://carto.com, create new accountor sign in with an existing one
* If you wish to show your existing data, import your map data to carto.com Editor/Builder. See guides about about this in [CARTO Docs page](https://carto.com/docs/carto-editor/workflow/)
* Create new Map. You can use various thematic maps, or just set colors and other styles for your map. See how the map works on the web. In fact you can use exactly same map image in web and mobile.
* Click Share map, and in this page you will get a URL ending with viz.json, the same json is used in Carto.js as well.

## 2. Creating a lience key for your app in carto.com key management
* Open carto.com and go to **Settings** (your avatar icon in top right of Dashboard) > **Your API Keys**. You should find **Mobile Apps** tab, where you can add new apps. _If you do not have Mobile Apps, then contact mobile-support@carto.com to activate it._  

### Android  
* Add new app, select _Android_ as type and provide your app's Package name (in AndroidManifest.xml). This will generate your _License Key_ that you need to register for CARTO's services  

### iOS  
* Add new app, select _iOS_ as type and provide your app's Bundle Identifier (in Info.plist under **Identity**). This will generate your _License Key_ that you need to register for CARTO's services

## 3. Creating a basic mobile app
* Create a new *Single View Application* in Xamarin (if you wish to develop multi-platform, choose Single View Application under **Native** and tick **Use Shared Library**)

## 4. Adding Carto Mobile SDK for Xamarin package
* Right click Packages -> Add Package
* Search for **Carto Mobile SDK for Xamarin** (NB! Be sure to have ticked **Show pre-release packages**) and add it

## 5. Adding MapView to your app  

### Android  

### iOS  