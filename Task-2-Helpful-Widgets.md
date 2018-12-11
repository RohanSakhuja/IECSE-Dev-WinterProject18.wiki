## Contents
 - TextFormField
 - RaisedButton
 - Padding
 - Container
 - Column
 - SizedBox
 - Image.asset() Contructor

### TextFormField  
- TextFormField wraps a TextField and provides it a functionality of a Form Hence providing additional functionality, such as validation and integration with other FormField widgets.
- A TextField widget allows the collection of information from the user. A text field lets the user enter text, either with a hardware keyboard or with an onscreen keyboard.

- ***Using Callback:***
To receive and function on the text field:
The text field calls the onChanged callback whenever the user changes the text in the field. 
If the user indicates that they are done typing in the field 
(e.g., by pressing a button on the soft keyboard), 
the text field calls the onSubmitted callback.

- ***Using Controller:***
To control the text that is displayed in the text field, use the controller. 
For example, to set the initial value of the text field, 
use a controller that already contains some text. 
The controller can also control the selection and composing region 
(and to observe changes to the text, selection, and composing region).

```dart
TextFormField(
  decoration: InputDecoration(
    labelText: 'Enter your username'
  ),
);
```

<img src="https://flutter.io/images/cookbook/form-validation.gif" width="350" height="600">

- Further, read:  
https://docs.flutter.io/flutter/material/TextField-class.html  
https://flutter.io/docs/cookbook#forms  
https://medium.com/flutter-community/a-deep-dive-into-flutter-textfields-f0e676aaab7a   

### RaisedButton
- Buttons are the clickable widgets that on click or hover would perform a callback.  A Raised button is a widget whose elevation increases when the button is pressed. Note: Use raised buttons to add dimension to otherwise mostly flat layouts

 - Some other type of Buttons,  
     1. FlatButton: As the name suggests its a button widget with no elevation.  
Note: Use flat buttons on toolbars, in dialogs, or inline with other content but offset 
from that content with padding so that the button's presence is obvious.
Avoid using flat buttons where they would blend in with other content.
     2. FloatingActionButton: They are that small bubble you see in the bottom right screen of the Gmail app

```dart
    RaisedButton(
      onPressed: (){
         print('Button Pressed');
      },
      color: Colors.red,
      elevation: 10.0,
      padding: EdgeInsets.all(8.0),
      child: new Text('Button'),
    );
```

<img  src="https://material.io/components/images/mdc_web_screenshots/buttons.png" width="360" height="300">

Further, read:  
https://medium.com/@yuvrajpandey24/working-with-raised-button-in-flutter-6f5c0f71aab3
https://flutter.io/docs/development/ui/widgets/material#Buttons

### Padding  
 - Padding is a widget that wraps other widgets to give them padding in all or specified directions. A container widget builds a padding widget.

```dart
Padding(
  padding: EdgeInsets.all(8.0),
  child: const Card(child: Text('Hello World!')),
)
```

 - Further, read:  
https://docs.flutter.io/flutter/widgets/Padding-class.html

### Container
 - The Container widget is used to contain a child widget with the ability to apply some styling properties. A container doesn't implement its properties directly. Instead, Container combines a number of simpler widgets together into a convenient package.  

```dart
Center(
  child: Container(
    margin: const EdgeInsets.all(10.0),
    color: const Color(0xFF00FF00),
    width: 48.0,
    height: 48.0,
  ),
)
```

 - Further, read:  
https://docs.flutter.io/flutter/widgets/Container-class.html  
https://flutterdoc.com/widgets-container-d8eee21ad2f4

### Column
 - A Column is a widget used to display child widgets in a vertical manner.
For horizontal manner, same properties apply to row(Only the alignment varies).

 - The Column widget does not scroll. 

 - If you have a line of widgets and want them to be able to scroll due to
 an insufficient room, consider using a ListView.  

 - To cause a child to expand to fill the available vertical space, 
wrap the child in an Expanded widget.  

 - To have the child widgets aligned use CrossAxisAlignment property.

 - If you only have one child, then consider using Align or Center to position the child.

```dart
Column(
  children: [
    Container(
      color: Colors.orange,
      child: FlutterLogo(
        size: 60.0,
      ),
    ),
    Container(
      color: Colors.blue,
      child: FlutterLogo(
        size: 60.0,
      ),
    ),
    Container(
      color: Colors.purple,
      child: FlutterLogo(
        size: 60.0,
      ),
    ),
  ],
)
```

<img src="https://cdn-images-1.medium.com/max/800/1*C30bf4NQY_ZhTFoVFw_LPg.png" width="350" height="600">

 - Further, Read:  
https://docs.flutter.io/flutter/widgets/Column-class.html  
https://flutterdoc.com/widgets-column-e129769fbcb3

### SizedBox  
 - Its a box with a specified size.

 - When given a child, this widget forces its child to have a specific width and/or height (assuming values are permitted by this widget's parent).

 - Note:
     1. If either the width or height is null, this widget will size itself to match the child's size in that dimension.
     2.  If not given a child, this widget will size itself to the given width and height, treating nulls as zero.

```dart
SizedBox(
  width: 200.0,
  height: 300.0,
  child: const Card(child: Text('Hello World!')),
)
```

<img src="https://user-images.githubusercontent.com/6027631/41279543-5c36d954-6e5f-11e8-82ae-2aec9594cf52.png" width="350" height="600">

- Further, Read:  
https://docs.flutter.io/flutter/widgets/SizedBox-class.html

### Image.asset() Constructor
 - The asset() constructor of class Image takes in the path of an image and draws it onto the screen.
```dart
   Image.asset('myImage.jpg');
```
- Note: You need to specify your asset path in the pubspec.yaml file before you can use it.  
     1. Create a folder named "assets" in your project directory.
     2. Add the image you want to use in that folder.
     3. Edit the pubspec.yaml, add an assets field.
     4. add the path of the image like shown below.
     5. save pubspec.yaml and use the image as shown in the code above.
```dart
name: flutter_examples
description: A new Flutter project.
version: 1.0.0+1

environment:
  sdk: ">=2.0.0-dev.68.0 <3.0.0"

dependencies:
  flutter:
    sdk: flutter
  cupertino_icons: ^0.1.2

dev_dependencies:
  flutter_test:
    sdk: flutter

flutter:
  uses-material-design: true
  assets:             // Adding the asset field
    - myImage.jpg     // Adding the image path if it exists in the assets folder

```

<img src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcT6Udtn5CptMvzYzwkm7rstDV2pOIAjmLVW8tM7yKtHNP5Hzae7LA" width="350" height="600">

 - Further, Read:  
https://docs.flutter.io/flutter/widgets/Image/Image.asset.html  
https://flutter.io/docs/development/ui/assets-and-images  

### Note: Follow this article for an in-depth and multiple use cases of layout widgets in Flutter  
### [Flutter Layout Cheat Sheet](https://medium.com/@tpolansk/flutter-layout-cheat-sheet-5363348d037e)