Using the watchPosition function, you can set callbacks that report the watch's position.

## Syntax

`kony.location.watchPosition(
    successcallback,
    errorcallback,
    positionoptions)`

## Parameters

### successcallback [Function] - Mandatory

The successcallback function specifies the callback function that must be executed when the API call is successful. The signature of the callback function is successcallback(position) where, position contains the coordinates of the geo-location that are created and returned by the API. It is an object that contains certain key-value pairs.

### coords [Object] - Coordinates that has the following key-value pairs:

|key	|Description |
|-------|:-----------|
|latitude (Number)|	Latitude in decimal degrees.|
|longitude (Number)|	Longitude in decimal degrees.|
|altitude (Number)|	Height of the location in meters above the ellipsoid.|
|accuracy (Number)|	Accuracy level of the latitude and longitude coordinates in meters.|
|altitudeaccuracy (Number(|	Accuracy level of the altitude coordinate in meters.|
|heading (Number)|	Direction of travel, specified in degrees counting clockwise relative to the true north.|
|speeding (Number)|	Current ground speed of the device, specified in meters per second.|
|timestamp (Number)|	Represents the time when the Position object was acquired.|
 

### errorcallback [Function] - Optional

The errorcallback function specifies the callback function that must be executed when the API call fails. The callback function has the following signature:

### errorcallback(positionerror)
positionerror is an object that has the following key-value pairs:

|key	|Description |
|-------|:-----------|
|code (Number)	|error code.|
message (String)|	 error message. The following are the pre-defined messages <br>PERMISSION_DENIED<br>POSITION_UNAVAILABLE<br>TIMEOUT |

### positionoptions [Object] - Optional

Using the positionoptions parameter, the user can customize the retrieval of the geolocation. It is an object that has the following key-value pairs:

|key	|Description |
|-------|:-----------|
|enableHighAccuracy (Boolean)|	Provides a hint to the implementation in order to receive the best possible result.|
|timeout (Number)	|Denotes the maximum length of time in milliseconds that is allowed to pass from the call.|
|maximumAge (Number)	|Indicates the application to accept a cached position whose age is no greater than the specified |time in milliseconds.|
|minimumDistance (Number)	|Minimum distance in meters between location updates.|
|minimumTime (Number)	|Minimum time in milliseconds between location updates.  |

### Return Values

|Return Value|Description |
|-------|:-----------|
|watchID (Number) | Returns a number that denotes the unique ID of the watch operation.|

 
### Example
```javascript
function successcallback1(position) {
    lblTest.text = "working with watchPosition success full call back";
    var geoPosition = "Latitude: " + position.coords.latitude;
    geoPosition = geoPosition + " Longitude: " + position.coords.longitude;
    geoPosition = geoPosition + " Altitude: " + position.coords.altitude;
    geoPosition = geoPosition + " Accuracy: " + position.coords.accuracy;
    geoPosition = geoPosition + " Altitude Accuracy: " + position.coords.altitudeAccuracy;
    geoPosition = geoPosition + " Heading: " + position.coords.heading;
    geoPosition = geoPosition + " Speeding: " + position.coords.speeding;
    geoPosition = geoPosition + " Timestamp: " + position.timestamp;
    alert(geoPosition);
}

function errorcallback1(positionerror) {
    lblTest.text = "working with watchPosition err call back";
    var errorMesg = "Error code: " + positionerror.code;
    errorMesg = errorMesg + " message: " + positionerror.message;
    alert(errorMesg);
}
var positionoptions = {
    maximumAge: 3000,
    minimumDistance: 5,
    minimumTime: 5000
};
watchID = kony.location.watchPosition(successcallback1, errorcallback1, positionoptions);
```
MVC###  Example

```javascript
watchID: null,
  watchPositionSuccessCallback: function(position) {
    /* 
    // position object will have the below properties .
      	latitute = position.coords.latitude
       longitude = position.coords.longitude
       altitude = position.coords.altitude
       atitudeAccuracy = position.coords.altitudeAccuracy
       heading = position.coords.heading
       speeding = position.coords.speeding
       timestamp = position.timestamp
     */
    alert(JSON.stringify(position));
  },
  watchPositionFailureCallback: function(error) {
    alert(JSON.stringify(error));
  },
  watchPositionOfDevice: function() {
    var self = this;
    var options = {};
    options.maximumAge = 1000;
    options.minimumTime = 2000; // time in milli seconds
    options.minimumDistance = 2; // distance in meters 
    this.watchID = kony.location.watchPosition(this.watchPositionSuccessCallback,this.watchPositionFailureCallback, options);
    /* Use-Cases:
	In tracking-based scenarios, the watchPosition() API can be used to 
    monitor a position
	*/
	
	/*Please see example of watchPosition() in "frmTrackingUserLocation" Form of sample app*/
  }
  ```

### Free Form Example

```javascript
watchID = null;

function watchPositionSuccessCallback(position) {
    /* 
        // position object will have the below properties .
       latitute = position.coords.latitude
       longitude = position.coords.longitude
       altitude = position.coords.altitude
       atitudeAccuracy = position.coords.altitudeAccuracy
       heading = position.coords.heading
       speeding = position.coords.speeding
       timestamp = position.timestamp
       */

    alert(JSON.stringify(position));
}

function watchPositionFailureCallback(error) {
    alert(JSON.stringify(error));
}

function watchPositionOfDevice() {
    var self = this;
    var options = {};
    options.maximumAge = 1000; // use cached position if exists in mentioned time(in milliseconds)
    options.minimumTime = 2000; // time criteria for location updates
    options.minimumDistance = 2; // distance criteria for location updates .
    watchID = kony.location.watchPosition(watchPositionSuccessCallback, watchPositionFailureCallback, options);
}
```
### Exceptions

LocationError

### Error Code

|Error Code|Description |
|-------|:-----------|
|1	|PERMISSION_DENIED|
|2	|POSITION_UNAVAILABLE|
|3	|TIMEOUT|
 
### Remarks

The behavior of this function depends on the underlying hardware platform. For example, if your app is running on Android and you set minimumTime and minimumDistance to their minimum possible values, the callback function in the successcallback parameter will not be called, as per the Android documentation.

This API takes one, two, or three arguments. When invoked, it must immediately return a number that uniquely identifies a watch operation and then asynchronously start the watch operation. This operation first attempts to obtain the current location of the device. Your app needs runtime permission from the end-user to obtain the current location of the device. If you call the API without obtaining the permission, platforms automatically pops up a system permission dialog box with Allow and Deny options, asking the end-user to grant permission to get the current location.

If the end-user taps the Allow option, the attempt is successful, the succesCallback is invoked (i.e. the handleEvent operation must be called on the callback object) with a new Position object, reflecting the current location of the device. If the attempt fails, the errorCallback is invoked with a new PositionError object, reflecting the reason for the failure.

If the end-user taps the Deny option, the errorcallback in invoked with the PERMISSON_DENIED error code and error message.

**Note**: The runtime permissions are applicable only in the iOS and Android platforms.

The watch operation continues to monitor the position of the device and invokes the appropriate callback every time this position changes. The watch operation continues until the clearwatch method is called with the corresponding identifier.

### Platform Availability

Available on all platforms except Desktop Web, Windows 7 Kiosk, IE8 and prior to IE8 releases.