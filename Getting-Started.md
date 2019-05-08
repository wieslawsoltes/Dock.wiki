# Avalonia Application

Create new [Avalonia MVVM Application](http://avaloniaui.net/docs/quickstart/create-new-project). For purpose of tutorial we will name the application `AvaloniaDockApplication`.

# Install Dock

### NuGet

`Dock` is delivered as a `NuGet` packages.

* `Install-Package Dock.Model.ReactiveUI`
* `Install-Package Dock.Avalonia`

### Nightly Builds

To use nightly builds add `https://www.myget.org/F/dock-nightly/api/v2` to your package sources.

### Final AvaloniaDockApplication.csproj

```XML
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <OutputType>Exe</OutputType>
    <TargetFrameworks>netcoreapp2.1;net461</TargetFrameworks>
  </PropertyGroup>
  <ItemGroup>
    <Folder Include="Models\" />
    <Compile Update="**\*.xaml.cs">
      <DependentUpon>%(Filename)</DependentUpon>
    </Compile>
    <AvaloniaResource Include="**\*.xaml">
      <SubType>Designer</SubType>
    </AvaloniaResource>
    <AvaloniaResource Include="Assets\*" />
  </ItemGroup>
  <ItemGroup>
    <PackageReference Include="Avalonia" Version="0.8.0" />
    <PackageReference Include="Avalonia.Desktop" Version="0.8.0" />
    <PackageReference Include="Avalonia.ReactiveUI" Version="0.8.0" />
    <PackageReference Include="Dock.Avalonia" Version="0.8.0" />
    <PackageReference Include="Dock.Model.ReactiveUI" Version="0.8.0" />
  </ItemGroup>
</Project>
```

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

### Final App.xaml

```XAML
<Application xmlns="https://github.com/avaloniaui"
             xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
             xmlns:local="clr-namespace:AvaloniaDockApplication"
             x:Class="AvaloniaDockApplication.App">
    <Application.DataTemplates>
        <local:ViewLocator/>
    </Application.DataTemplates>

    <Application.Styles>
        <StyleInclude Source="avares://Avalonia.Themes.Default/DefaultTheme.xaml"/>
        <StyleInclude Source="avares://Avalonia.Themes.Default/Accents/BaseLight.xaml"/>
        <StyleInclude Source="avares://Dock.Avalonia/Controls/DockPanelSplitter.xaml"/>
        <StyleInclude Source="avares://Dock.Avalonia/Controls/ProportionalStackPanelSplitter.xaml"/>
        <StyleInclude Source="avares://Dock.Avalonia/Controls/DockTarget.xaml"/>
        <StyleInclude Source="avares://Dock.Avalonia/Controls/DockToolChrome.xaml"/>
        <StyleInclude Source="avares://Dock.Avalonia/Controls/MetroWindow.xaml"/>
    </Application.Styles>

    <Application.Resources>
        <SolidColorBrush x:Key="ApplicationAccentBrushLow">#007ACC</SolidColorBrush>
        <SolidColorBrush x:Key="ApplicationAccentBrushMed">#1C97EA</SolidColorBrush>
        <SolidColorBrush x:Key="ApplicationAccentBrushHigh">#52B0EF</SolidColorBrush>
        <SolidColorBrush x:Key="ApplicationAccentForegroundBrush">#F0F0F0</SolidColorBrush>
    </Application.Resources>

</Application>
```

# MainWindow.xaml

### Namespaces

Add `xmlns:idc="clr-namespace:Dock.Avalonia.Controls;assembly=Dock.Avalonia"` namespace to main window.

### Control

Replace defaults:

```XAML
<TextBlock Text="{Binding Greeting}" HorizontalAlignment="Center" VerticalAlignment="Center"/>
```
with the dock control:
```XAML
<idc:DockControl DataContext="{Binding Layout}"/>
```

### MainWindow.xaml

```XAML
<Window xmlns="https://github.com/avaloniaui"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
        xmlns:vm="clr-namespace:AvaloniaDockApplication.ViewModels;assembly=AvaloniaDockApplication"
        xmlns:idc="clr-namespace:Dock.Avalonia.Controls;assembly=Dock.Avalonia"
        xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
        xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
        mc:Ignorable="d" d:DesignWidth="800" d:DesignHeight="450"
        x:Class="AvaloniaDockApplication.Views.MainWindow"
        Icon="/Assets/avalonia-logo.ico"
        Title="AvaloniaDockApplication">

    <Design.DataContext>
        <vm:MainWindowViewModel/>
    </Design.DataContext>

    <idc:DockControl DataContext="{Binding Layout}"/>

</Window>
```

# MainWindowViewModel.cs

Add `Dock` related properties `Factory`, `Layout` and `CurrentView` to the  main window view model.

```C#
using Dock.Model;
using ReactiveUI;

namespace AvaloniaDockApplication.ViewModels
{
    public class MainWindowViewModel : ViewModelBase
    {
        private IDockFactory _factory;
        private IView _layout;
        private string _currentView;

        public IDockFactory Factory
        {
            get => _factory;
            set => this.RaiseAndSetIfChanged(ref _factory, value);
        }

        public IView Layout
        {
            get => _layout;
            set => this.RaiseAndSetIfChanged(ref _layout, value);
        }

        public string CurrentView
        {
            get => _currentView;
            set => this.RaiseAndSetIfChanged(ref _currentView, value);
        }
    }
}
```

# Models

TODO

# ViewModels

TODO

# MainDockFactory.cs

TODO

# Views

TODO

# ViewLocator.cs

Add support for `IView` in `ViewLocator`.

```C#
using System;
using Avalonia.Controls;
using Avalonia.Controls.Templates;
using AvaloniaDockApplication.ViewModels;
using Dock.Model;

namespace AvaloniaDockApplication
{
    public class ViewLocator : IDataTemplate
    {
        public bool SupportsRecycling => false;

        public IControl Build(object data)
        {
            var name = data.GetType().FullName.Replace("ViewModel", "View");
            var type = Type.GetType(name);

            if (type != null)
            {
                return (Control)Activator.CreateInstance(type);
            }
            else
            {
                return new TextBlock { Text = "Not Found: " + name };
            }
        }

        public bool Match(object data)
        {
            return data is ViewModelBase || data is IView;
        }
    }
}
```

# Program.cs

TODO
