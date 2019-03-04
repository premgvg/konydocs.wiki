The SegmentedUI widget is a container that contains data of a certain type. A Segment helps you to display a certain type of information at one place, which makes it easier for users to view the requisite information.

You can use the Segment widget to get data from services, group services together, use templates to create the layout of each row, perform actions when users click a record, implement animations for each row, and much more. These features have been explained in detail here:

Data Handling: Retrieve data from various services and display it in your application by using Segment widgets. For example, if you have a service that contains the data of all the employees in an organization, you can retrieve this information and display it in your application by using a Segment widget.

[Segment Basics Video](https://www.youtube.com/embed/0I4lu_Gvp4M)
[Segment Advanced Video](https://youtu.be/eKsHBTKgjs8)

# doLayout Event
This event is invoked for every widget when the widget position and dimensions are computed.

## Syntax
```
doLayout()
```
### Read/Write

Read + Write

### Remarks

This event is invoked for all the widgets placed inside flex containers. This event is invoked in the order in which the widgets are added to the widget hierarchy and expect the frame property of the widget is calculated and available for use within this event.

This event is used to set the layout properties of child widgets in the relation to self and peer widgets whose layout is not yet performed.

When doLayout event is called in a Segment, the platform will add the context parameter.

The number of times this event invoked may vary per platform. It is not recommended to write business logic assuming that this function is invoked only once when there is a change in positional or dimensional properties. This event will not trigger when transformations are applied though widget is moved or scaled or rotated from its original location.

### Example
```
//doLayout example
button1 = createButton("Button1", null, doLayoutButton1);
button2 = createButton("Button2", null, doLayoutButton2);
button3 = createButton("Button3", null, doLayoutButton3);

function doLayoutButton1() {
    kony.print("Calling doLayoutButton1 " + button1.frame["height"]);
    button2.top = button1.frame["height"];
}

function doLayoutButton2() {
    kony.print("Calling doLayoutButton2 " + (button2.frame["y"] + button2.frame["height"]));
    button3.top = button2.frame["y"] + button2.frame["height"];
}

var widgetCount = 1;

function createButton(text, actionCallback, doLayoutCallback) {
    var button = new kony.ui.Button({
        "id": "button" + widgetCount,
        "isVisible": true,
        "text": text,
        "skin": "skin5",
        "onClick": actionCallback
    }, {
        "margin": [0, 0, 0, 0],
        "widgetAlignment": constants.WIDGET_ALIGN_CENTER,
        "contentAlignment": constants.CONTENT_ALIGN_MIDDLE_LEFT,
        "containerWeight": 100
    }, {});
    if (doLayoutCallback) {
        kony.print("do Layout callback:" + doLayoutCallback);
        button.doLayout = doLayoutCallback;
    }
    widgetCount++;
    return button;
}
```
****Platform Availability****

* iOS
* Android
* Windows
* SPA