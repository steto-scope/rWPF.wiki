# Controls

## IPv4 Field

![IPv4 Field](http://blog.recursivebytes.com/screenshots/ipv4field.PNG "IPv4Field Control")

| | Property | Type | Description |
| -- | -- | -- | -- |
| ![Property](http://blog.recursivebytes.com/screenshots/property.png) | IP | IPAddress | Associated IP | 
| ![Property](http://blog.recursivebytes.com/screenshots/property.png) | NetmaskOnly | bool | If true, User can only enter/paste valid Subnetmasks. NOTICE: Non-Subnetmask IPs can still be bound yet |
| ![Property](http://blog.recursivebytes.com/screenshots/property.png) | FirstOctett | byte | aka Class A byte | 
| ![Property](http://blog.recursivebytes.com/screenshots/property.png) | SecondOctett | byte | aka Class B byte | 
| ![Property](http://blog.recursivebytes.com/screenshots/property.png) | ThirdOctett | byte | aka Class C byte | 
| ![Property](http://blog.recursivebytes.com/screenshots/property.png) | FourthOctett | byte | aka Host byte | 

Good to know:
* consists of 4 TextBoxes with 3 Dots (TextBlock) in between
* Supports Copy/Paste: Ctrl+C copies the whole IP, Ctrl+V pastes an IP across all 4 Textboxes
* You can bind to IP or the individual Octetts or both (the control will enforce the coherence between the Octetts and the IP Properties)


## ProgressSlider

![Progress Slider](http://blog.recursivebytes.com/screenshots/progressslider1.png "ProgressSlider Control")

A ProgressBar with the ability to set the Value in the UI. Has a Minimum and Maximum-Button and can display the Value inside the Control. Inherits RangeBase.

| | Name | Type | Default | Description |
| -- | -- | -- | -- | -- |
| ![Property](http://blog.recursivebytes.com/screenshots/property.png) | DisplayMinButton | bool | true | Shows/Hides the Set-Minimum-Button | 
| ![Property](http://blog.recursivebytes.com/screenshots/property.png) | DisplayMaxButton | bool | true | Shows/Hides the Set-Maximum-Button | 
| ![Property](http://blog.recursivebytes.com/screenshots/property.png) | IsReadOnly | bool | false |  |
| ![Property](http://blog.recursivebytes.com/screenshots/property.png) | TickAmount | double | 100 |  |  
| ![Property](http://blog.recursivebytes.com/screenshots/property.png) | IsSnapToTickEnabled | bool | true |  | 
| ![Property](http://blog.recursivebytes.com/screenshots/property.png) | DisplayPreview | bool | true | Enables/Disables the MouseOver-Effect ![Mouseover Slider](http://blog.recursivebytes.com/screenshots/progressslider2.png.png)   | 
| ![Property](http://blog.recursivebytes.com/screenshots/property.png) | PreviewForeground | Brush | Brushes.Orange | Bar-Brush of Preview | 
| ![Property](http://blog.recursivebytes.com/screenshots/property.png) | PreviewOpacity | double | 0.75 |  | 
| ![Property](http://blog.recursivebytes.com/screenshots/property.png) | MinimumButtonGeometry | Geometry | Icon Geometry |  | 
| ![Property](http://blog.recursivebytes.com/screenshots/property.png) | MaximumButtonGeometry | Geometry | Icon Geometry |  | 
| ![Property](http://blog.recursivebytes.com/screenshots/property.png) | ValueConverter | IMultiValueConverter | PercentageConverter | Converter used to display Value. If null, Value is shown | 

Good to know:
* currently there's no support for vertical Orientation or display of Ticks
* The control should apply any Theme like default controls
* The Preview should work with a stylus as well


# Value Converters (rwpf.Converters)

| Name | Description | Converter Parameter | Convert Back |
| -- | -- | -- | -- |
| BoolToCursorConverter | Useful for clickable TextBlocks. Default: Hand | System.Windows.Input.Cursor object |	no |
| ByteToStringConverter | Converts a single byte to a String | - | yes |
| InverseBooleanConverter | Flips a boolean | - |yes |
| IsNullConverter | Converts null to true | - | no |
| IsNotNullConverter | Converts null to false | - | no |
| IsNotNullToVisibilityConverter | Returns Visible if not null, Collapsed or CommandParameter else | System.Windows.Visibity Flag | no |


# TypeConverters (rwpf.TypeConverters)

| Name | Description |
| -- | -- |
| IPAddressConverter | Enabled XAML-Parsing of IPAddress objects |


# Helpers (rwpf.Helpers)

## ToggleHelper

Helper-class with attached properties for ToggleButton-based controls.

| | Name | Type |
| -- | -- | -- |
| ![Property](http://blog.recursivebytes.com/screenshots/property.png) | OriginalValue | bool? |

When set to true or false any missmatch with IsChecked will set FontWeight to bold to indicate a change of the property. Works with CheckBox, RadioButton and ToggleButton. Example:

    <CheckBox IsChecked="{Binding UseGPU}" Content="Use GPU Acceleration" r:ToggleHelper.OriginalValue="{Binding UseGPU, Mode=OneTime}" />  

