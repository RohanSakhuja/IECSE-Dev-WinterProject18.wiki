# Introduction
### Q. What are Widgets?  
- Widgets are the building blocks of a flutter app, everything is a widget in Flutter. From the appbar on the top of the screen to a Button on the screen.
### Q. But why everything is a widget?  
- Having each component as a widget makes it easier to enclose other widgets into that widget, for example, if we define an appbar on the top of the screen, we might want to enclose a text, icon, animation in it. Having all those as a widget makes it easier to make custom compositions and this way you can define your own widgets that you might want to use later.  

![](https://cdn-images-1.medium.com/max/800/1*yZgMX0qV2fScc_CJ8tXgEQ.png)

# Stateful and Stateless Widgets
Every Widget can be either stateful or stateless
- ***Stateless Widgets:*** As the name suggests, these are the widgets that lack a state and are immutable(unable to change) over time. In essence, we can say that these widgets are built only once. Example- Text Widget.  

- ***Stateful Widgets:*** These are the widgets which have a state, that means they can change over time and are mutable(can change) over time. These are the widgets are rebuilt every time there's a change in the state of the widget. Example - A checkbox, changes when tapped.  

You can read more about Stateful and Stateless Widgets here: [Stateful or Stateless widgets?
](https://flutterdoc.com/stateful-or-stateless-widgets-42a132e529ed)   

![Stateless Widget](https://flutter.io/assets/get-started/ios/hello-world-fad4740be104b1bd5b78ceef49c3f1699a0dc7391f96133f9f8af3bfee929fcf.png)
<img src="http://androidkt.com/wp-content/uploads/2017/08/Listview-With-Checkbox.png" width="350" height="689">  