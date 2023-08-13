### Introduction

Some people have asked how to set dark and light themes in Seer.  This wiki attempts to outline the steps.

First, Seer is a Qt app.  So it relies on Qt Styles to set the theme.  This also suggests to use the KDE desktop for better integration.  However, this is not required. There are ways to use the Gnome or other desktops.  The key is to have Qt Styles installed on your machine.

### Default Styles

Qt comes with these styles built in.

* Plastik
* Windows
* Fusion

These affect the look of components (text fields, drop lists, etc.) in Seer, however, they don't affect the color. The color comes from the desktop settings. And for the KDE desktop, there is a config dialog for setting colors.

![image](https://github.com/epasveer/seer/assets/44415985/36016ba7-b505-4a88-ab09-ef7b5db68fec)

So, normal Qt Styles honor the desktop's color scheme.

### Dark Styles

Some Qt Styles not only affect the look of components, they also include a color scheme. Light or Dark.

Here's a list of Dark themes. They have "dark" in their names. These are not affected by your desktop settings. The colors are set in the style.

![image](https://github.com/epasveer/seer/assets/44415985/e202025b-1d26-4ff9-bb85-1eccebf1f95d)

### How to get Styles

As mentioned, Qt comes with three default styles. If you want others, check your distribution.

Here are github links for some dark Qt Styles.

https://github.com/FedoraQt/adwaita-qt
<br>
https://github.com/FedoraQt/QGnomePlatform

And this page is a good reference for mixing Qt and Gnome.

https://wiki.archlinux.org/title/Uniform_look_for_Qt_and_GTK_applications#Styles_for_both_Qt_and_GTK

### Setting the Style in Seer

Seer can select a Qt Style via the Seer toolbar. Seer looks on your system and lists the styles available.  The ones with "dark" in their names use a dark set of colors. The ones without "dark" or "light" rely on your desktop color scheme.

![image](https://github.com/epasveer/seer/assets/44415985/77ac06be-8d8a-4ad8-957d-ffbe38532a5b)

Select the "dark" style you want to use. Seer will probably look like this.

![image](https://github.com/epasveer/seer/assets/44415985/63d0edf4-8dd3-4bcb-b072-da292a3121a5)

The entire Seer app has a "dark" color scheme except for the editor area.  Seer maintains the color scheme for editors independant of the rest of the app.

Configure the editor area color scheme via:
```
Settings -> Configuration -> Editor
```
![image](https://github.com/epasveer/seer/assets/44415985/e5ebbf92-5a90-48f4-96cc-f849ce6b509c)

Select the "dark" theme and click "Apply". You will see the code preview example updated with the new color scheme.

![image](https://github.com/epasveer/seer/assets/44415985/a4353bd7-aeb4-4609-9aa9-f5eab9da18f0)

You can further edit the color scheme.

![image](https://github.com/epasveer/seer/assets/44415985/742e36d0-754f-43ee-8fb0-da19dd8c929a)

Seer can change the color for certain language constructs (keyword, comment, etc).  Think of syntax highlighters.  Currently, Seer supports only C or C++ highlighting.

These language constructs can have their own color scheme.
```
* Text                   General text
* Assembly Text          Text in the assembly tab
* Margin                 Left margin. (Line numbers and breakpoints)
* Current Line           Current line being executed
* Match                  Matching text when searching
* Class                  C++ class name
* Quotation              C/C++ quoted string
* Function               C/C++ function name
* Comment                C/C++ comment   // ...
* Multiline Comment      C/C++ multiline comment   /* ... */
* Keyword                C/C++ keyword (if, else, ...)
```

For each of them, you can change these text attributes.
```
* Weight                 Normal or Bold
* Style                  Normal or Italic
* Foreground color       Any color for the text's background
* Background color       Any color the the text
```

When selecting the color, double-click the current color to bring up a color dialog.


### Setting the Style from the command line

If you know the name of a style, you can launch Seer with the style name. You don't need to set the style using the toolbar.

Here's an example using the "kvantum" dark style.  Of course you need to change the colors used in the editor tabs.
```
$ seergdb -style=kvantum --start hellosegv
```
![image](https://github.com/epasveer/seer/assets/44415985/9aa618bd-f703-4b40-b158-ed3e5a113cbf)


### Saving the new settings

Click "OK" to use the new settings.  However, they are not saved permamently.  To do that, use 
```
Settings -> Save Configuration ...
```
![image](https://github.com/epasveer/seer/assets/44415985/43446bd9-1676-4615-bceb-1da5f1fe1dd9)

This will make the changes permament.

