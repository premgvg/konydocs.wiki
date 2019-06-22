# kony.location.ClearWatch

When invoked, the clearWatch first checks the value of the given watchID argument. If this value does not correspond to any previously started watch process, then the method returns immediately without performing any further action. Otherwise, the watch process identified by the watchID argument is stopped immediately and no further callbacks are invoked.

## Syntax

kony.location.clearWatch(
    watchID);

## Parameters

Function	Description
watchID [Number] - Mandatory	
Specifies the number that uniquely identifies the watch.

## Example

```javascript
kony.location.clearWatch(watchID);
MVC

stopWatchingPosition: function() {
    try {
        kony.location.clearWatch(this.watchID); // clears/stops watching position of the user which was being monitored using watchPosition API
        alert("Cleared !");
    } catch (exception) {
        alert(exception);
    }

    /* Please see example of clearWatch() in "frmTrackingUserLocation" Form of sample app */
}
Free Form

function stopWatchingPosition () {
  try{
    kony.location.clearWatch(watchID); // clears/stops watching position of the user which was being monitored using watchPosition API
    alert("Cleared !");
  }catch(exception){
    alert(exception);
  }
}
```
## Return Values

None.

## Exceptions

LocationError

Error

## Platform Availability

Available on all platforms except Desktop Web and Windows 7 Kiosk.