# ModernWPF Documentation

This is a library that allows you to create a modern-style application in WPF 4 or higher.
Use these links to jump to a section.

[TOC]

## Features overview
+ Easily create border-less window with resizing drop-shadows like VS 2012 or Office 2013 without using WindowStyle="None" property.

+ All standard chrome behaviors are supported (caption area, icon area, aero snap, etc.).

+ Does NOT require inheriting from a custom Window class.

+ Modern theme in this lib is optional. The border-less windows is a blank canvas so developers can use other theming lib.

+ Chrome only applies to one window (unless set in styles) so different windows in a single process can have different border colors.


## Getting started
This documentation starts with a new WPF application for the examples.
To begin using this library just add the [ModernWPF](https://www.nuget.org/packages/modernwpf)
package to the project via nuget.

```
Install-Package ModernWPF `
```


###Using only the chrome border

On the MainWindow.xaml file add the modern namespace prefix:

```xml
xmlns:modern="http://modernwpf"
```

You can now convert the window into a modern window by adding this property under the window
```xml
<modern:Chrome.Chrome>
    <modern:Chrome />
</modern:Chrome.Chrome>
```

![Chrome markup](https://raw.githubusercontent.com/soukoku/ModernWPF/master/images/xaml-chrome-markup.png)

Becomes this window

![Blank window](https://raw.githubusercontent.com/soukoku/ModernWPF/master/images/window-blank.png)

This window is a blank canvas with these basic features:

+ resizable drop-shadow (if window is resizable)
+ working caption area (icon area click and caption area drag move)


You can style the window however you want, including providing
your own control buttons and window icon/title. To further customize the border color
or the caption height, add these properties:

![Chrome custom markup](https://raw.githubusercontent.com/soukoku/ModernWPF/master/images/xaml-chrome-markup-custom.png)

and the window becomes

![Blank red window](https://raw.githubusercontent.com/soukoku/ModernWPF/master/images/window-blank-red.png)


Each window can define its own border color this way if necessary, or you can create a global 
window style in App.xaml so all windows can use the same color like this:

![App.xaml markup](https://raw.githubusercontent.com/soukoku/ModernWPF/master/images/xaml-app-basic.png)

and remove the chrome-related stuff from MainWindow.xaml, adding only the new style.

![MainWindow.xaml markup](https://raw.githubusercontent.com/soukoku/ModernWPF/master/images/xaml-window-basic.png)

If you put a control in the caption area and it needs interactivity (i.e. a button),
you will have to set the attached property Chrome.IsHitTestVisible so it will work. 
The property can also be added to a container element.

```xml
<!--on a single interactive element-->
<Button modern:Chrome.IsHitTestVisible="True">Test Button</Button>

<!--or on a container-->
<StackPanel modern:Chrome.IsHitTestVisible="True">
    <Button>Test Button</Button>
    <Button>Test Button</Button>
    <Button>Test Button</Button>
</StackPanel>
```

You are done at this point if you do not need any control styles provided by this library and want to 
use control styles from other libraries.


###Using the included modern styles
To use the various extra control features from this library you will need to add some resource dictionaries. 
Put these three resource references in App.xaml and make the window reference the ModernWindow style.

In App.xaml, add the 3 resource dictionaries (choose ONLY one set or the other, not both).
```xml
<Application x:class="WpfApplication1.App"
             xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
             xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
             xmlns:modern="http://modernwpf"
             startupuri="MainWindow.xaml">
    <Application.Resources>
        <ResourceDictionary>
            <ResourceDictionary.MergedDictionaries>

                <!--add these 3 if you want to explicitly refer to any of the Modern* styles for a control -->
                <ResourceDictionary Source="/ModernWPF;component/Themes/ModernBase.xaml" />
                <ResourceDictionary Source="/ModernWPF;component/Themes/ModernLight.xaml" />
                <ResourceDictionary Source="/ModernWPF;component/Themes/ModernStylesExplicit.xaml" />


                <!--add these 3 if you want to have common controls use the modern styles by default -->
                <ResourceDictionary Source="/ModernWPF;component/Themes/ModernBase.xaml" />
                <ResourceDictionary Source="/ModernWPF;component/Themes/ModernLight.xaml" />
                <ResourceDictionary Source="/ModernWPF;component/Themes/ModernStyles.xaml" />
            </ResourceDictionary.MergedDictionaries>
        </ResourceDictionary>
    </Application.Resources>
</Application>
```

In MainWindow.xaml
```xml
<Window x:class="WpfApplication1.MainWindow"
        xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
        xmlns:modern="http://modernwpf"
        Title="MainWindow" Height="350" Width="525"
        Style="{StaticResource ModernWindow}">
    <Grid>

    </Grid>
</Window>
```
Run-time result

![Modern window](https://raw.githubusercontent.com/soukoku/ModernWPF/master/images/window-modern.png)

The ModernWindow style automatically provides the caption icon/title and control buttons.

The ModernWindow style exclude the caption area from developers (no controls can be placed on top).
To get the full canvas again use the ModernWindowFull style. You can put any controls you need
onto the caption area with the full style but will have to take care to not overlap the built-in elements.

To turn off icon and title parts add these attached properties to the window. This leaves
only the control boxes and is usually what most people need.

```xml
<Window x:class="WpfApplication1.MainWindow"
        xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
        xmlns:modern="http://modernwpf"
        modern:Chrome.ShowCaptionIcon="False" modern:Chrome.ShowCaptionText="False">
</Window>
```

##Theme details
###Resource files
The three resource xaml files are always necessary if you want to use the built-in control style.

+ ModernBase.xaml - contains the font and sizes that are applicable to the modern theme.

+ ModernLight.xaml - contains the brushes for the light color theme. 
There is also a ModernDark.xaml file for dark theme, and you only ever specify one or the other.

+ ModernStylesExplicit.xaml - contains the common control style definitions. 
This resource provides only named styles. The naming convention is typically Modern[ControlType]
(e.g. ModernButton or ModernTextBox). 

+ ModernStyles.xaml - makes common control implicitly use modern styles defined in ModernStyles.xaml 
You will not need to include ModernStyles.xaml when using this resource.

###Accents
The resource files can only do so much with the default blue accent. To change the accent you will
have to do it in code. The ModernTheme class is what you will use to change either the style (light/dark)
or the accent color. 

```csharp
// to change to dark theme
ModernTheme.ApplyTheme(ModernTheme.Theme.Dark, ModernTheme.CurrentAccent);

// to change to light theme
ModernTheme.ApplyTheme(ModernTheme.Theme.Light, ModernTheme.CurrentAccent);

```

The library contains some built-in accents if you want to use them, or you can create
one yourself.

```csharp
// get list of built-in accents for some purposes like data binding
var builtIns = ModernTheme.PredefinedAccents;

// Accent class has named const strings for pre-defined accent names
var builtInRed = ModernTheme.GetPredefinedAccent(Accent.Red);

// change theme to red accent
ModernTheme.ApplyTheme(ModernTheme.Theme.Dark, builtInRed);
// or use pre-defined name directly
ModernTheme.ApplyTheme(ModernTheme.Theme.Dark, Accent.Red);

// can also use your own accent with a terrible color choice
var myAccent = new Accent("my dim accent", Colors.DimGray);
ModernTheme.ApplyTheme(ModernTheme.Theme.Light, myAccent);

```


##Extra control features
When using the ModernStyles.xaml resource file, various common controls automatically 
get extra "modern" behaviors.

###TextBox
By default a TextBox that has content will show a clear text button

![TextBox clear button](https://raw.githubusercontent.com/soukoku/ModernWPF/master/images/textbox-clearbtn.png)

To turn this off for a TextBox use the TextBoxUI.ShowClearButton attached property:

```xml
<TextBox modern:TextBoxUI.ShowClearButton="False"></TextBox>
```

Two attached properties from TextBoxUI also allows you to set content before and after
the text (but inside the "box"):

```xml
<!--textbox with leading visual-->
<TextBox>
    <modern:TextBoxUI.LeadingElement>
        <!--some visual element here-->
    </modern:TextBoxUI.LeadingElement>
</TextBox>

<!--textbox with trailing visual-->
<TextBox>
    <modern:TextBoxUI.TrailingElement>
        <!--some visual element here-->
    </modern:TextBoxUI.TrailingElement>
</TextBox>
```

An example with leading element

![Leading element](https://raw.githubusercontent.com/soukoku/ModernWPF/master/images/textbox-leading.png)



A watermark string is also supported both on TextBox and PasswordBox when there's no content:

```xml
<TextBox modern:TextBoxUI.WatermarkText="Enter user name" Margin="2"></TextBox>
<PasswordBox modern:TextBoxUI.WatermarkText="Enter password" Margin="2"></PasswordBox>
```

![Watermarks](https://raw.githubusercontent.com/soukoku/ModernWPF/master/images/textbox-watermark.png)


###ScrollViewer
A ScrollViewer can support horizontal scroll via mouse wheel in two ways:

+ Set the following to true to simulate h-scroll. When vertical scrolling does not apply (at top/end) 
the normal mouse scroll will become horizontal scroll.

```xml
modern:ScrollViewerUI.SimulateHWheel="True"
```
+ Set the following to true to handle actual h-scroll (tilt or other mechanism). 

```xml
modern:ScrollViewerUI.HandleHWheel="True"
```

If for whatever reason you want the scroll bars to be over the content rather than its own
you can also do that:
```xml
modern:ScrollViewerUI.OverContent="True"
```

##Custom controls

###AnimatedScrollViewer
This custom ScrollViewer animates the scrolling when it's done via mouse wheel or scrollbar click. 
Keyboard-based scroll does not animate. 

```xml
<modern:AnimatedScrollViewer>
    <!--other content-->
</modern:AnimatedScrollViewer>
```

###DialogControl
This is a custom UserControl that you can inherit from to provide an in-window dialog behavior.