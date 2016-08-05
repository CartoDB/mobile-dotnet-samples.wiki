# Getting started with Xamarin

This is a basic guide on how to get started with CARTO Mobile SDK in Xamarin. It's made a common use-case: you have some map-based that you want to visualize on a mobile map, and possibly in web as well. Then you may want to add some interactions with your map view.

**Overview**  
1. Uploading your data to carto.com, create a map visualization (optional)  
2. Creating a license key for your app in carto.com key management  
  * Android  
  * iOS  
1. Actual numbers don't matter, just that it's a number  
1. Creating a minimal mobile app  
4. Adding Carto Mobile SDK for Xamarin package  
5. Adding CARTO MapView to your app  
  * Android  
  * iOS  

1. Uploading your data to carto.com, create a map visualization (optional)  
2. Creating a license key for your app in carto.com key management  
  * Android  
  * iOS  
1. Actual numbers don't matter, just that it's a number  
1. Actual numbers don't matter, just that it's a number  
4. And another item.  
  * Android  
  * iOS  

## 1. Uploading your data to carto.com
* Open http://carto.com, create new accountor sign in with an existing one
* If you wish to show your existing data, import your map data to carto.com Editor/Builder. See guides about about this in [CARTO Docs page](https://carto.com/docs/carto-editor/workflow/)
* Create new Map. You can use various thematic maps, or just set colors and other styles for your map. See how the map works on the web. In fact you can use exactly same map image in web and mobile.
* Click Share map, and in this page you will get a URL ending with viz.json, same json is used in Carto.js also.

## 2. Creating a lience key for your app in carto.com key management
### 2.1 Android
### 2.2 iOS
* For your own app or new app take a note of the **Bundle Identifier** of your app - this was provided in the previous step. You define it in the app project when you add app, usually something something in com._yourcompany.yourapp_ format
* Open carto.com and go to **Settings** (your avatar icon in top right of Dashboard) > **Your API Keys**. You should find **Mobile Apps** tab, where you can add new apps. _If you do not have Mobile Apps, then contact mobile-support@carto.com to activate it._
* Add new app, select _iOS_ as type and provide your Bundle ID. This will generate you _License Key_ what you need for your code

## 3. Creating a minimal mobile app
* Create a new *Single View Application* in Xamarin (if you wish to develop multi-platform, choose *Native Single View Application* with a *Shared Library*)

## 4. Adding Carto Mobile SDK for Xamarin package
* Right click Packages -> Add Package
* Search for *Carto Mobile SDK for Xamarin* (be sure you have ticked *'Show pre-release packages'*) and add it

## 5. Add MapView to your app.
### 5.1 Android
### 5.2 iOS