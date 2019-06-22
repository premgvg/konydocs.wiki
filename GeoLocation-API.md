The GeoLocation API defines a high-level interface to location information, such as latitude and longitude associated with the mobile device. The API uses the common sources of location information such as the Global Positioning System (GPS) to infer details such as IP address, RFID, WiFi and Bluetooth MAC addresses, and GSM/CDMA cell IDs. This API does not always return the device's actual location.

The API is designed to enable both one-shot position `[getCurrentPosition](https://docs.kony.com/konylibrary/visualizer/New%20folder/viz_api_dev_guide/content/kony.location_functions.htm#getCurrentPosition)` requests and repeated position [watchPosition](https://docs.kony.com/konylibrary/visualizer/New%20folder/viz_api_dev_guide/content/kony.location_functions.htm#watchPosition) updates, as well as the ability to explicitly query the cached positions. Location information is represented by latitude and longitude coordinates.

The GeoLocation APIs are modeled after W3C GeoLocation specification. 

[Overview](https://github.com/premgvg/docs/wiki/Responsive-Design#overview) <br>  https://youtu.be/IrQ3XbR7buM 

The Geolocation API uses the kony.location namespace to define various functions.

You can get the current position of the device using the [getCurrentPosition](https://docs.kony.com/konylibrary/visualizer/New%20folder/viz_api_dev_guide/content/kony.location_functions.htm#getCurrentPosition) function, continue to watch the position of the device using the [watchPosition](https://docs.kony.com/konylibrary/visualizer/New%20folder/viz_api_dev_guide/content/kony.location_functions.htm#watchPosition) function, and stop tracking the device movement by using the [clearWatch](https://docs.kony.com/konylibrary/visualizer/New%20folder/viz_api_dev_guide/content/kony.location_functions.htm#kony.loc)function.

Note: The phone.mylocation function is deprecated and should not be used in new software. However, there is still [documentation](https://docs.kony.com/konylibrary/visualizer/New%20folder/viz_api_dev_guide/content/kony.location_deprecated.htm#phone.my) for it.

To view the functionality of the Geolocation API in action, download the sample Location application from the link below. Once the application is downloaded, build and preview the application using the Kony Quantum App.



The Geolocation API uses the `kony.location` namespace and the following API elements.

Function	Description
kony.location.getCurrentPosition	Retrieves the current location of the device.
kony.location.watchPosition	Sets callbacks that report the watch's position.
kony.location.clearWatch	Verifies the value of the given watchID argument. If the value corresponds to a previously started watch process, the process is stopped immediately.
 

 