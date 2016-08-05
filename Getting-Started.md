# Getting started with Xamarin

This is a basic guide on how to get started with CARTO Mobile SDK in Xamarin. It's made a common use-case: you have some map-based that you want to visualize on a mobile map, and possibly in web as well. Then you may want to add some interactions with your map view.

**Table of contents**  

1. Uploading your data to carto.com, create a map visualization (optional)  
2. Creating a license key for your app in carto.com key management  
  * Android  
  * iOS  
3. Creating a minimal mobile app  
4. Adding Carto Mobile SDK for Xamarin package  
5. Adding CARTO MapView to your app  
  * Android  
  * iOS  
6. Configuring map using viz.json of your CARTO visualization (optional)  
  * Android  
  * iOS  
7. Adding additional data: pins, user location etc. to the map  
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
* Remove the template code (Button and click counter) from MainActivity.cs
* Remove tempate code from Main.axml

Your Main.axml should look like:
```
<?xml version="1.0" encoding="utf-8"?>
<RelativeLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:orientation="vertical"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:minWidth="25px"
    android:minHeight="25px">
    <carto.ui.MapView
        android:id="@+id/mapView"
        android:layout_width="match_parent"
        android:layout_height="match_parent" />
</RelativeLayout>
```
Or, alternatively, if you prefer to write your view programmatically, it should look like:
```
using Android.Content;
using Carto.Ui;

namespace CartoSample.Droid
{
	public class MyMapView : MapView
	{
		public MyMapView(Context context) : base (context)
		{
			
		}
	}
}
```

At this point your MainActivity.cs should look like:
```
[Activity(Label = "Carto Xamarin Sample", MainLauncher = true, Icon = "@mipmap/icon")]
public class MainActivity : Activity
{
	const string LICENSE = "<YOUR-LICENSE-KEY>";

	protected MapView MapView { get; set; }
	protected Projection BaseProjection = new EPSG3857();

	protected override void OnCreate(Bundle savedInstanceState)
	{
		base.OnCreate(savedInstanceState);

		// Register license
		MapView.RegisterLicense(LICENSE, ApplicationContext);

		// Set our view from the "main" layout resource
		SetContentView(Resource.Layout.Main);
		MapView = (MapView)FindViewById(Resource.Id.mapView);

		// Set our view from a View.cs file
		MapView = new MyMapView(this);
		SetContentView(MapView);

		// 2. Add base map
		AssetPackage styleAssets = new ZippedAssetPackage(AssetUtils.LoadAsset("nutibright-v2a.zip"));
		CartoOnlineVectorTileLayer baseLayer = new CartoOnlineVectorTileLayer("nutiteq.osm", styleAssets);
		MapView.Layers.Add(baseLayer);

		// 3. Set default location and zoom
		MapPos berlin = BaseProjection.FromWgs84(new MapPos(13.38933, 52.51704));
		MapView.SetFocusPos(berlin, 0);
		MapView.SetZoom(10, 0);
	}
}
```
**NB!** Do not SetContentView() twice in your application. Two approaches here are written as an example

### iOS  

## 6. Configuring map using viz.json of your CARTO visualization (optional)

### Android

Add MyCartoVisBuilder.cs:
```
public class MyCartoVisBuilder : CartoVisBuilder
{
	VectorLayer vectorLayer; // vector layer for popups
	MapView mapView;

	public MyCartoVisBuilder(MapView mapView, VectorLayer vectorLayer)
	{
		this.mapView = mapView;
		this.vectorLayer = vectorLayer;
	}

	public override void SetCenter(MapPos mapPos)
	{
		mapView.SetFocusPos(mapView.Options.BaseProjection.FromWgs84(mapPos), 1.0f);
	}

	public override void SetZoom(float zoom)
	{
		mapView.SetZoom(zoom, 1.0f);
	}

	public override void AddLayer(Layer layer, Variant attributes)
	{
		// Add the layer to the map view
		mapView.Layers.Add(layer);

		// Check if the layer has info window. In that case will add a custom UTF grid event listener to the layer.
		Variant infoWindow = attributes.GetObjectElement("infowindow");

		if (infoWindow.Type == VariantType.VariantTypeObject)
		{
			TileLayer tileLayer = (TileLayer)layer;
			tileLayer.UTFGridEventListener = new MyUTFGridEventListener(vectorLayer, infoWindow);
		}
	}
}
```

Add MyUTFGridEventListener.cs:
```
public class MyUTFGridEventListener : UTFGridEventListener
{
	VectorLayer vectorLayer;
	//Variant infoWindow;

	public MyUTFGridEventListener(VectorLayer vectorLayer, Variant infoWindow)
	{
		this.vectorLayer = vectorLayer;
		//this.infoWindow = infoWindow;
	}

	public override bool OnUTFGridClicked(UTFGridClickInfo clickInfo)
	{
		LocalVectorDataSource vectorDataSource = (LocalVectorDataSource)vectorLayer.DataSource;

		// Clear previous popups
		vectorDataSource.Clear();

		// Multiple vector elements can be clicked at the same time, we only care about the one
		// Check the type of vector element
		BalloonPopup clickPopup = null;
		BalloonPopupStyleBuilder styleBuilder = new BalloonPopupStyleBuilder();

		// Configure style
		styleBuilder.LeftMargins = new BalloonPopupMargins(0, 0, 0, 0);
		styleBuilder.TitleMargins = new BalloonPopupMargins(6, 3, 6, 3);

		// Make sure this label is shown on top all other labels
		styleBuilder.PlacementPriority = 10;

		// Show clicked element variant as JSON string
		string desc = clickInfo.ElementInfo.ToString();

		clickPopup = new BalloonPopup(clickInfo.ClickPos, styleBuilder.BuildStyle(), "Clicked", desc);

		vectorDataSource.Add(clickPopup);

		return true;
	}
}
```

Add the following method to your activity class:
```
void UpdateVis(string url)
{
	ThreadPool.QueueUserWorkItem(delegate
	{
		MapView.Layers.Clear();

		// Create overlay layer for Popups
		Projection projection = MapView.Options.BaseProjection;
		LocalVectorDataSource source = new LocalVectorDataSource(projection);
		VectorLayer layer = new VectorLayer(source);

		// Create VIS loader
		CartoVisLoader loader = new CartoVisLoader();
		loader.DefaultVectorLayerMode = true;
		MyCartoVisBuilder builder = new MyCartoVisBuilder(MapView, layer);

		try
		{
			loader.LoadVis(builder, url);
		}
		catch (Exception e)
		{
			Toast.MakeText(this, e.Message, ToastLength.Short);
		}

		MapView.Layers.Add(layer);
	});
}
```

Add the following snippet to your activity's OnCreate:
```
// 4. Load vis
string url = "http://documentation.carto.com/api/v2/viz/2b13c956-e7c1-11e2-806b-5404a6a683d5/viz.json";
UpdateVis(url);
```

Run your app and it should show this map (if you use sample URL):

![](https://raw.githubusercontent.com/CartoDB/mobile-ios-samples/master/sample_viz_mobile.png?aa)


### iOS

Open your Main.storyboard file and click on your "View", then under *Properties* and *Identity* change the Name to Map and Class to **MapView**, from standard **UIView**. This lets the storyboard know it's supposed to inherit from MapView. It should look like this:

![](https://raw.githubusercontent.com/CartoDB/mobile-dotnet-samples/issue-3/sample-xamarin-identity.png?aa)

Now that your View know's it's not a UIView, let's do the same to the controller. It should inherit from **GLKit.GLKViewController**. You then register your license and set up a basic map. 

Your controller should look like this:

```
public partial class ViewController : GLKit.GLKViewController
{
	const string LICENSE = "<YOUR-LICENSE-KEY>";

	protected MapView MapView { get { return View as MapView; } }

	protected Projection BaseProjection = new EPSG3857();

	public ViewController(IntPtr handle) : base(handle)
	{
		MapView.RegisterLicense(LICENSE);
	}

	public override void ViewDidLoad()
	{
		base.ViewDidLoad();

		// Initialize map
		var styleAsset = AssetUtils.LoadAsset("nutibright-v2a.zip");
		var baseLayer = new CartoOnlineVectorTileLayer("nutiteq.osm", new ZippedAssetPackage(styleAsset));
		MapView.Layers.Add(baseLayer);

		// 3. Set default location and zoom
		MapPos berlin = BaseProjection.FromWgs84(new MapPos(13.38933, 52.51704));
		MapView.SetFocusPos(berlin, 0);
		MapView.SetZoom(10, 0);
	}

}
```

## 7. Adding additional data: pins, user location etc. to the map

### Android
### iOS





