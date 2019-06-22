# kony.location.getCurrentPosition

Using the getCurrentPostion function, you can get the current location of the device.

## Syntax

```kony.location.getCurrentPosition(
    successcallback, 
    errorcallback, 
    positionoptions)
```

## Parameters

### successcallback [Function] - Mandatory
The successcallback function specifies the callback function that must be executed when the API call is successful. The signature of the callback function is successcallback(position) where, position contains the coordinates of the geo-location that are created and returned by the API. It is an object that contains certain key-value pairs.

coords [Object] - Coordinates that has the following key-value pairs:

| Tables        | Are           |
| ------------- |:-------------:| 
| col 3 is      | right-aligned | 
| col 2 is      | centered      | 
| zebra stripes | are neat      |  
| col 3 is      | right-aligned | 
| col 2 is      | centered      | 
| zebra stripes | are neat      |  
| col 3 is      | right-aligned | 
| col 2 is      | centered      | 
| zebra stripes | are neat      |  


| Key                 | Description           |
| -------------       |:-------------:| 
| lattitude           | Latitude in decimal degrees | 
| longitude           | Longitude in decimal degrees      | 
| altitude            | Height of the location in meters above the ellipsoid     |  
| accuracy            | Accuracy level of the latitude and longitude coordinates in meters | 
| altitudeaccuracy    | Accuracy level of the altitude coordinate in meters      | 
| heading             | Direction of travel, specified in degrees counting clockwise relative to the true north      |  
|speeding             | Current ground speed of the device, specified in meters per second | 
| timestamp           | Represents the time when the Position object was acquired      | 
| zebra stripes       | are neat      |  

| key |	Description |
| latitude Number	|Latitude in decimal degrees. |
| longitude Number|	Longitude in decimal degrees.|
| altitude Number	|Height of the location in meters above the ellipsoid.|
| accuracy Number	|Accuracy level of the latitude and longitude coordinates in meters.|
| altitudeaccuracy Number|	Accuracy level of the altitude coordinate in meters.|
| heading Number	|Direction of travel, specified in degrees counting clockwise relative to the true north.|
| speeding Number	|Current ground speed of the device, specified in meters per second.|
| timestamp Number|	Represents the time when the Position object was acquired.|


| key |	Description |
| latitude [Number]	|Latitude in decimal degrees. |
| longitude [Number]|	Longitude in decimal degrees.|
| altitude [Number]	|Height of the location in meters above the ellipsoid.|
| accuracy [Number]	|Accuracy level of the latitude and longitude coordinates in meters.|
| altitudeaccuracy [Number]|	Accuracy level of the altitude coordinate in meters.|
| heading [Number]	|Direction of travel, specified in degrees counting clockwise relative to the true north.|
| speeding [Number]	|Current ground speed of the device, specified in meters per second.|
| timestamp [Number]|	Represents the time when the Position object was acquired.|

key	Description
latitude [Number]	Latitude in decimal degrees.
longitude [Number]	Longitude in decimal degrees.
altitude [Number]	Height of the location in meters above the ellipsoid.
accuracy [Number]	Accuracy level of the latitude and longitude coordinates in meters.
altitudeaccuracy [Number]	Accuracy level of the altitude coordinate in meters.
heading [Number]	Direction of travel, specified in degrees counting clockwise relative to the true north.
speeding [Number]	Current ground speed of the device, specified in meters per second.
timestamp [Number]	Represents the time when the Position object was acquired.
 

### errorcallback [Function] - Optional

The errorcallback function specifies the callback function that must be executed when the API call fails. The callback function has the following signature:

errorcallback(positionerror)- positionerror is an object that has the following key-value pairs:

key	Description
code [Number]	error code.
message [String]	
error message. The following are the pre-defined messages:

PERMISSION_DENIED
POSITION_UNAVAILABLE
TIMEOUT

### positionoptions [Object] - Optional

Using the positionoptions parameter, the user can customize the retrieval of the geolocation. It is an object that has the following key-value pairs:

key	Description
enableHighAccuracy [Boolean]	Provides a hint to the implementation in order to receive the best possible result.
timeout [Number]	Denotes the maximum length of time in milliseconds that is allowed to pass from the call.
maximumAge [Number]	Indicates the application to accept a cached position whose age is no greater than the specified time in milliseconds.
useBestProvider	Set to true to improve the reliability of calls to this function on Android devices. Omitting this option on Android could cause calls to this function to have intermittent timeouts. 
### Example

```/******************************************************************
 *	Name    : getCurrentPosition function
 *	Author  : Kony
 *	Purpose : This function helps to get the current location
 *******************************************************************/
function getPosition() {
    var positionoptions = {
        timeout: 15000
    }; // 15 secs 
    kony.location.getCurrentPosition(successcallback, errorcallback, positionoptions);
}

// Callback that is executed on success of getCurrentPosition function.
function successcallback(position) {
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

// Callback that is executed on error of getCurrentPosition function.
function errorcallback(positionerror) {
    var errorMesg = "Error code: " + positionerror.code;
    errorMesg = errorMesg + " message: " + positionerror.message;
    alert(errorMesg);
}
```
### MVC Example

```currentPositionSuccessCallback: function(position) {
    /* 
  //  position object will have the below properties .
         latitude = position.coords.latitude 
         longitude = position.coords.longitude
         altitude = position.coords.altitude
         atitudeAccuracy = position.coords.altitudeAccuracy
         heading = position.coords.heading
         speeding = position.coords.speeding
         timestamp = position.timestamp
    */
    alert(JSON.stringify(position));
    /* use the position depending on the use case ,some of the use cases are listed below .    
	1. Get the nearby events(like ATMs, Restaurants …etc.)  based on the user current location
	2. In a tracking-based scenario ,use as an initial position of the user .
	*/

},
currentPositionFailureCallback: function(error) {
    alert(JSON.stringify(error));
},
getCurrentPositionOfDevice: function() {
    var options = {};
    options.enableHighAccuracy = true; //  uses provider that gets accurate location
    options.timeout = 10000; // timeout in milliseconds
    kony.location.getCurrentPosition(this.currentPositionSuccessCallback, this.currentPositionFailureCallback, options);
}

/* Please see example of getCurrentPosition() in "frmTrackingUserLocation" Form of sample app*/
```

### Free form Example

```function currentPositionSuccessCallback(position) {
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
  /* use the position depending on the use case ,some of the use cases are listed below .    
	1. Get the nearby events(like ATMs, Restaurants …etc.)  based on the user current location
	2. In a tracking-based scenario ,use as an initial position of the user .
	*/

}

function currentPositionFailureCallback(error) {
  alert(JSON.stringify(error));
}

function getCurrentPositionOfDevice () {
  var options = {};
  options.enableHighAccuracy = true; 
  options.timeout = 10000; // timeout in milli seconds    
  kony.location.getCurrentPosition(currentPositionSuccessCallback, currentPositionFailureCallback, options);
}
```

### Return Values

None

### Exceptions

LocationError

### Error Codes

Error Code	Description
1	PERMISSION_DENIED
2	POSITION_UNAVAILABLE
3	TIMEOUT


### Remarks

This API takes up to three arguments. When invoked, the API returns and asynchronously attempts to obtain the current location of the device. The app on which this API is used must contain runtime permission from the end-user to obtain the current location of the device. If the API is invoked without obtaining the permission, device native platforms automatically display a system permission dialog box with Allow and Deny options. The end-user can grant permission to get the current location.

If the end-user taps the Allow option, the attempt is successful, the successCallback is invoked (i.e. the handleEvent operation must be called on the callback object) with a new Position object, reflecting the current location of the device. If the attempt fails, the errorCallback is invoked with a new PositionError object, reflecting the reason for the failure. This is applicable only for Android and iOS platforms.

If the end-user taps the Deny option, the errorcallback is invoked with the PERMISSON_DENIED error code and error message.

**Note**: Runtime permissions are applicable only on iOS and Android platforms

### Platform Availability

Available on all platforms except Windows 7 Kiosk and prior to IE8 releases.