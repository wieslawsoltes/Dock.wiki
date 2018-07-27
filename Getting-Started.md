# Install

Dock is delivered as a NuGet package.

* Add `https://www.myget.org/F/dock-nightly/api/v2` to your package sources.
* `Install-Package Dock.Model.ReactiveUI`
* `Install-Package Dock.Avalonia`

# App.xaml

Add to your `App.xaml` the following styles and resources.

```XAML
<Application.Styles>
    <StyleInclude Source="resm:Dock.Avalonia.Controls.DockPanelSplitter.xaml?assembly=Dock.Avalonia"/>
    <StyleInclude Source="resm:Dock.Avalonia.Controls.ProportionalStackPanelSplitter.xaml?assembly=Dock.Avalonia"/>
    <StyleInclude Source="resm:Dock.Avalonia.Controls.DockTarget.xaml?assembly=Dock.Avalonia"/>
    <StyleInclude Source="resm:Dock.Avalonia.Controls.DockToolChrome.xaml?assembly=Dock.Avalonia"/>
    <StyleInclude Source="resm:Dock.Avalonia.Controls.MetroWindow.xaml?assembly=Dock.Avalonia"/>
</Application.Styles>
```
```XAML
<Application.Resources>
    <SolidColorBrush x:Key="ApplicationAccentBrush">#007ACC</SolidColorBrush>
    <SolidColorBrush x:Key="ApplicationAccentBrushLight">#1C97EA</SolidColorBrush>
    <SolidColorBrush x:Key="ApplicationAccentForegroundBrush">#F0F0F0</SolidColorBrush>
</Application.Resources>
```
