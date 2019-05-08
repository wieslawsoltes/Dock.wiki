# Avalonia Application

Create new [Avalonia MVVM Application](http://avaloniaui.net/docs/quickstart/create-new-project).

# Install Dock

### NuGet

`Dock` is delivered as a `NuGet` package.

* `Install-Package Dock.Model.ReactiveUI`
* `Install-Package Dock.Avalonia`

### Nightly Builds

To use nightly builds add `https://www.myget.org/F/dock-nightly/api/v2` to your package sources.

# App.xaml

Add to your `App.xaml` the following styles and resources.

### Styles

```XAML
<Application.Styles>
    <StyleInclude Source="avares://Avalonia.Themes.Default/DefaultTheme.xaml"/>
    <StyleInclude Source="avares://Avalonia.Themes.Default/Accents/BaseLight.xaml"/>
    <StyleInclude Source="avares://Dock.Avalonia/Controls/DockPanelSplitter.xaml"/>
    <StyleInclude Source="avares://Dock.Avalonia/Controls/ProportionalStackPanelSplitter.xaml"/>
    <StyleInclude Source="avares://Dock.Avalonia/Controls/DockTarget.xaml"/>
    <StyleInclude Source="avares://Dock.Avalonia/Controls/DockToolChrome.xaml"/>
    <StyleInclude Source="avares://Dock.Avalonia/Controls/MetroWindow.xaml"/>
</Application.Styles>
```

### Resources
```XAML
<Application.Resources>
    <SolidColorBrush x:Key="ApplicationAccentBrushLow">#007ACC</SolidColorBrush>
    <SolidColorBrush x:Key="ApplicationAccentBrushMed">#1C97EA</SolidColorBrush>
    <SolidColorBrush x:Key="ApplicationAccentBrushHigh">#52B0EF</SolidColorBrush>
    <SolidColorBrush x:Key="ApplicationAccentForegroundBrush">#F0F0F0</SolidColorBrush>
</Application.Resources>
```

