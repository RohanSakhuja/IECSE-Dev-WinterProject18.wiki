## Contents
 - Stateless Widget
 - Stateful Widget
 - Scaffold Widget
 - ListTile Widget
 - ListView Widget
 - ListView.builder Constructor

### Stateless Widget
A Stateless Widget has no state, it can be written by extending(inheriting) to the 'StatelessWidget' class.  
***Syntax***
```dart
class example extends StatelessWidget{
  @override
  Widget build(BuildContext context) {
      // TODO: implement build
      return null;
    }
}
```  

***Example***
```dart
class example extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return new Scaffold(
      body: new Padding(padding: new EdgeInsets.all((MediaQuery.of(context).size.width)/3.0),
        child: new Column(
          crossAxisAlignment: CrossAxisAlignment.center,
          mainAxisAlignment: MainAxisAlignment.center,
          children: <Widget>[
            new Text("Element 1"),
            new Text("Element 2"),
            new Text("Element 3")
          ],
        ),),
    );
  }
}
````

### Stateful Widget
A Stateful Widget has a State object, to create a Statful Widget, you need to extend(inherit) the 'StatefulWidget' class. And create a State class of that widget.  

***Syntax***
```dart
class example extends StatefulWidget{
  exampleState createState() => new exampleState();
}

class exampleState extends State<example>{
  @override
  Widget build(BuildContext context) {
      // TODO: implement build
      return null;
    }
}
```
***Example***
```dart
class pageState extends State<pageCreate> {
  bool isStateOne = true;
  bool isStateTwo = false;
  bool isStateThree = false;

  void setStateOne() {
    setState(() {
      isStateOne = true;
      isStateTwo = false;
      isStateThree = false;
    });
  }

  void setStateTwo() {
    setState(() {
      isStateOne = false;
      isStateTwo = true;
      isStateThree = false;
    });
  }

  void setStateThree() {
    setState(() {
      isStateOne = false;
      isStateTwo = false;
      isStateThree = true;
    });
  }

  @override
  Widget build(BuildContext context) {
    return new Scaffold(
      body: new Padding(padding: new EdgeInsets.all((MediaQuery.of(context).size.width)/3.0),
      child: new Column(
        crossAxisAlignment: CrossAxisAlignment.center,
        mainAxisAlignment: MainAxisAlignment.center,
        children: <Widget>[
          new Text( isStateOne ? "StateOne" : ( isStateTwo ? "StateTwo" : "StateThree" ) ),
          new RaisedButton(onPressed: setStateOne,child: new Text("StateOne"),),
          new RaisedButton(onPressed: setStateTwo,child: new Text("StateTwo"),),
          new RaisedButton(onPressed: setStateThree,child: new Text("StateThree"),),
        ],
      ),),
    );
  }
}
class pageCreate extends StatefulWidget {
  @override
  createState() => new pageState();
}
```
<img src="https://github.com/RohanSakhuja/IECSE-Dev-WinterProject18/blob/master/wiki%20assets/statelessexample.png" width="350" height="600">
<img src="https://github.com/RohanSakhuja/IECSE-Dev-WinterProject18/blob/master/wiki%20assets/statefulExample.gif" width="350" height="600">

### Scaffold Widget
Scaffold is the Widget that lets you create an appbar and a body of your Material app.
[Documentation](https://docs.flutter.io/flutter/material/Scaffold-class.html)  
[Sample Apps](https://flutter.io/docs/catalog/samples/Scaffold)  

- ***Appbar***  
Appbar as the name suggests, is a bar on the app, used to show important icons mostly.
[Documentation](https://docs.flutter.io/flutter/material/AppBar-class.html)

- ***Center***  
Center is a widget that centers its children to the widget enclosing it.
[Documentation](https://docs.flutter.io/flutter/widgets/Center-class.html)

- ***Text***  
Text widget is used to display text, it takes a string as parameter, and some optional text styling properties.
[Documentation](https://docs.flutter.io/flutter/widgets/Text-class.html)

***Example Program***
```dart
import 'package:flutter/material.dart';

void main() => runApp(MyApp());

class MyApp extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      title: 'Welcome to Flutter',
      home: Scaffold(
        appBar: AppBar(
          title: Text('Welcome to Flutter'),
        ),
        body: Center(
          child: Text('Hello World'),
        ),
      ),
    );
  }
}
```

![](https://flutter.io/assets/get-started/ios/hello-world-fad4740be104b1bd5b78ceef49c3f1699a0dc7391f96133f9f8af3bfee929fcf.png)

### ListTile Widget
It is a single fixed height row that usually contains some text and icons. [Documentation](https://docs.flutter.io/flutter/material/ListTile-class.html)  

### ListView Widget
It is the most commonly used scrolling widget, it displays its children one by one in the scroll direction(horizontal or vertical). [Documentation](https://docs.flutter.io/flutter/widgets/ListView-class.html)  
[Basic List example](https://flutter.io/docs/cookbook/lists/basic-list)  
[Horizontal List example](https://flutter.io/docs/cookbook/lists/horizontal-list)

### ListView.builder Constructor
ListView.builder is used to build a ListView from a source of widgets(list of widgets) but they are built not at once, but when they are scrolled to. [Documentation](https://docs.flutter.io/flutter/widgets/ListView/ListView.builder.html)  
[Example](https://flutter.io/docs/cookbook/lists/long-lists)  

<img src="https://flutter.io/images/cookbook/basic-list.png" width="320" height="569">
<img src="https://flutter.io/images/cookbook/horizontal-list.gif" width="320" height="569">
<img src="https://flutter.io/images/cookbook/long-lists.gif" width="320" height="569">