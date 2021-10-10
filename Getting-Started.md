# Avalonia Application

Create new [Avalonia MVVM Application](http://avaloniaui.net/docs/quickstart/create-new-project). For purpose of tutorial we will name the application `AvaloniaDockApplication`.

The complete sample `Avalonia MVVM Application` with docking support can be found [here](https://github.com/wieslawsoltes/AvaloniaDockApplication).

# Install Dock

### NuGet

`Dock` is delivered as a `NuGet` packages.

* `Install-Package Dock.Avalonia`
* `Install-Package Dock.Model.ReactiveUI`

### Nightly Builds

To use nightly builds add `https://www.myget.org/F/dock-nightly/api/v2` to your package sources.

### Final AvaloniaDockApplication.csproj

```XML
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <OutputType>WinExe</OutputType>
    <TargetFramework>net5.0</TargetFramework>
  </PropertyGroup>
  <ItemGroup>
    <AvaloniaResource Include="Assets\*" />
  </ItemGroup>
  <ItemGroup>
    <PackageReference Include="Avalonia" Version="0.10.7" />
    <PackageReference Include="Avalonia.Desktop" Version="0.10.7" />
    <PackageReference Include="Avalonia.Diagnostics" Version="0.10.7" />
    <PackageReference Include="Avalonia.ReactiveUI" Version="0.10.7" />
    <PackageReference Include="Dock.Avalonia" Version="0.10.7" />
    <PackageReference Include="Dock.Model.ReactiveUI" Version="0.10.7" />
  </ItemGroup>
</Project>
```

# App.xaml

Add to your `App.xaml` the following styles.

### Styles

```XAML
<Application.Styles>
    <FluentTheme Mode="Light"/>
    <StyleInclude Source="avares://Dock.Avalonia/Themes/DockFluentTheme.axaml"/>
</Application.Styles>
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
        <FluentTheme Mode="Light"/>
        <StyleInclude Source="avares://Dock.Avalonia/Themes/DockFluentTheme.axaml"/>
    </Application.Styles>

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
<idc:DockControl Layout="{Binding Layout}"/>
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
        Width="800" Height="450" WindowState="Normal"
        Background="{DynamicResource ThemeBackgroundBrush}"
        Icon="/Assets/avalonia-logo.ico"
        Title="AvaloniaDockApplication">

    <Design.DataContext>
        <vm:MainWindowViewModel/>
    </Design.DataContext>

    <idc:DockControl Layout="{Binding Layout}"/>

</Window>
```

### MainWindow.axaml.cs

```C#
using Avalonia;
using Avalonia.Controls;
using Avalonia.Markup.Xaml;

namespace AvaloniaDockApplication.Views
{
    public class MainWindow : Window
    {
        public MainWindow()
        {
            InitializeComponent();
#if DEBUG
            this.AttachDevTools();
#endif
        }

        private void InitializeComponent()
        {
            AvaloniaXamlLoader.Load(this);
        }
    }
}
```

# Models

Create data model.

### TestDocument.cs

```C#
namespace AvaloniaDockApplication.Models.Documents
{
    public class TestDocument
    {
    }
}
```

### LeftBottomTool1.cs

```C#
namespace AvaloniaDockApplication.Models.Tools
{
    public class LeftBottomTool1
    {
    }
}
```

### LeftBottomTool2.cs

```C#
namespace AvaloniaDockApplication.Models.Tools
{
    public class LeftBottomTool2
    {
    }
}
```

### LeftTopTool1

```C#
namespace AvaloniaDockApplication.Models.Tools
{
    public class LeftTopTool1
    {
    }
}
```

### LeftTopTool2.cs

```C#
namespace AvaloniaDockApplication.Models.Tools
{
    public class LeftTopTool2
    {
    }
}
```

### RightBottomTool1.cs

```C#
namespace AvaloniaDockApplication.Models.Tools
{
    public class RightBottomTool1
    {
    }
}
```

### RightBottomTool2.cs

```C#
namespace AvaloniaDockApplication.Models.Tools
{
    public class RightBottomTool2
    {
    }
}
```

### RightTopTool1.cs

```C#
namespace AvaloniaDockApplication.Models.Tools
{
    public class RightTopTool1
    {
    }
}
```

### RightTopTool2.cs

```C#
namespace AvaloniaDockApplication.Models.Tools
{
    public class RightTopTool2
    {
    }
}
```

### DemoData.cs

```C#
namespace AvaloniaDockApplication.Models
{
    public class DemoData
    {
    }
}
```

# ViewModels

Create view models.

### MainWindowViewModel.cs

Add `Dock` related properties `Factory`, `Layout` and `CurrentView` to the  main window viewmodel.

```C#
using Dock.Model.Core;
using ReactiveUI;

namespace AvaloniaDockApplication.ViewModels
{
    public class MainWindowViewModel : ViewModelBase
    {
        private IFactory _factory;
        private IDock _layout;
        private string _currentView;

        public IFactory Factory
        {
            get => _factory;
            set => this.RaiseAndSetIfChanged(ref _factory, value);
        }

        public IDock Layout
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

### MainViewModel.cs

```C#
using Dock.Model.ReactiveUI.Controls;

namespace AvaloniaDockApplication.ViewModels
{
    public class MainViewModel : RootDock
    {
    }
}
```

### TestDocumentViewModel.cs

```C#
using Dock.Model.ReactiveUI.Controls;

namespace AvaloniaDockApplication.ViewModels.Documents
{
    public class TestDocumentViewModel : Document
    {
    }
}
```

### LeftBottomTool1ViewModel.cs

```C#
using Dock.Model.ReactiveUI.Controls;

namespace AvaloniaDockApplication.ViewModels.Tools
{
    public class LeftBottomTool1ViewModel : Tool
    {
    }
}
```

### LeftBottomTool2ViewModel.cs

```C#
using Dock.Model.ReactiveUI.Controls;

namespace AvaloniaDockApplication.ViewModels.Tools
{
    public class LeftBottomTool2ViewModel : Tool
    {
    }
}
```

### LeftTopTool1ViewModel.cs

```C#
using Dock.Model.ReactiveUI.Controls;

namespace AvaloniaDockApplication.ViewModels.Tools
{
    public class LeftTopTool1ViewModel : Tool
    {
    }
}
```

### LeftTopTool2ViewModel.cs

```C#
using Dock.Model.ReactiveUI.Controls;

namespace AvaloniaDockApplication.ViewModels.Tools
{
    public class LeftTopTool2ViewModel : Tool
    {
    }
}
```

### RightBottomTool1ViewModel.cs

```C#
using Dock.Model.ReactiveUI.Controls;

namespace AvaloniaDockApplication.ViewModels.Tools
{
    public class RightBottomTool1ViewModel : Tool
    {
    }
}
```

### RightBottomTool2ViewModel.cs

```C#
using Dock.Model.ReactiveUI.Controls;

namespace AvaloniaDockApplication.ViewModels.Tools
{
    public class RightBottomTool2ViewModel : Tool
    {
    }
}
```

### RightTopTool1ViewModel.cs

```C#
using Dock.Model.ReactiveUI.Controls;

namespace AvaloniaDockApplication.ViewModels.Tools
{
    public class RightTopTool1ViewModel : Tool
    {
    }
}
```

### RightTopTool2ViewModel.cs

```C#
using Dock.Model.ReactiveUI.Controls;

namespace AvaloniaDockApplication.ViewModels.Tools
{
    public class RightTopTool2ViewModel : Tool
    {
    }
}
```

### MainDockFactory.cs

Create main dock factory to connect data model with view models. Dock factory also initializes the layout tree for dock control.

```C#
using System;
using System.Collections.Generic;
using System.Linq;
using Avalonia.Data;
using AvaloniaDockApplication.Models.Documents;
using AvaloniaDockApplication.Models.Tools;
using AvaloniaDockApplication.ViewModels;
using AvaloniaDockApplication.ViewModels.Documents;
using AvaloniaDockApplication.ViewModels.Tools;
using Dock.Avalonia.Controls;
using Dock.Model.Controls;
using Dock.Model.Core;
using Dock.Model.ReactiveUI;
using Dock.Model.ReactiveUI.Controls;
using ReactiveUI;

namespace AvaloniaDockApplication
{
    public class MainDockFactory : Factory
    {
        private IDocumentDock _documentDock;
        private readonly object _context;

        public MainDockFactory(object context)
        {
            _context = context;
        }
 
        public override IRootDock CreateLayout()
        {
            var document1 = new TestDocumentViewModel
            {
                Id = "Document1",
                Title = "Document1"
            };

            var document2 = new TestDocumentViewModel
            {
                Id = "Document2",
                Title = "Document2"
            };

            var leftTopTool1 = new LeftTopTool1ViewModel
            {
                Id = "LeftTop1",
                Title = "LeftTop1"
            };

            var leftTopTool2 = new LeftTopTool2ViewModel
            {
                Id = "LeftTop2",
                Title = "LeftTop2"
            };

            var leftBottomTool1 = new LeftBottomTool1ViewModel
            {
                Id = "LeftBottom1",
                Title = "LeftBottom1"
            };

            var leftBottomTool2 = new LeftBottomTool2ViewModel
            {
                Id = "LeftBottom2",
                Title = "LeftBottom2"
            };

            var rightTopTool1 = new RightTopTool1ViewModel
            {
                Id = "RightTop1",
                Title = "RightTop1"
            };

            var rightTopTool2 = new RightTopTool2ViewModel
            {
                Id = "RightTop2",
                Title = "RightTop2"
            };

            var rightBottomTool1 = new RightBottomTool1ViewModel
            {
                Id = "RightBottom1",
                Title = "RightBottom1"
            };

            var rightBottomTool2 = new RightBottomTool2ViewModel
            {
                Id = "RightBottom2",
                Title = "RightBottom2"
            };

            var documentDock = new DocumentDock
            {
                Id = "DocumentsPane",
                Title = "DocumentsPane",
                Proportion = double.NaN,
                ActiveDockable = document1,
                VisibleDockables = CreateList<IDockable>
                (
                    document1,
                    document2
                )
            };

            documentDock.CanCreateDocument = true;
            documentDock.CreateDocument = ReactiveCommand.Create(() =>
            {
                var index = documentDock.VisibleDockables?.Count + 1;
                var document = new TestDocumentViewModel {Id = $"Document{index}", Title = $"Document{index}"};
                this.AddDockable(documentDock, document);
                this.SetActiveDockable(document);
                this.SetFocusedDockable(documentDock, document);
            });

            var mainLayout = new ProportionalDock
            {
                Id = "MainLayout",
                Title = "MainLayout",
                Proportion = double.NaN,
                Orientation = Orientation.Horizontal,
                ActiveDockable = null,
                VisibleDockables = CreateList<IDockable>
                (
                    new ProportionalDock
                    {
                        Id = "LeftPane",
                        Title = "LeftPane",
                        Proportion = double.NaN,
                        Orientation = Orientation.Vertical,
                        ActiveDockable = null,
                        VisibleDockables = CreateList<IDockable>
                        (
                            new ToolDock
                            {
                                Id = "LeftPaneTop",
                                Title = "LeftPaneTop",
                                Proportion = double.NaN,
                                ActiveDockable = leftTopTool1,
                                VisibleDockables = CreateList<IDockable>
                                (
                                    leftTopTool1,
                                    leftTopTool2
                                ),
                                Alignment = Alignment.Left,
                                GripMode = GripMode.Visible
                            },
                            new ProportionalDockSplitter()
                            {
                                Id = "LeftPaneTopSplitter",
                                Title = "LeftPaneTopSplitter"
                            },
                            new ToolDock
                            {
                                Id = "LeftPaneBottom",
                                Title = "LeftPaneBottom",
                                Proportion = double.NaN,
                                ActiveDockable = leftBottomTool1,
                                VisibleDockables = CreateList<IDockable>
                                (
                                    leftBottomTool1,
                                    leftBottomTool2
                                ),
                                Alignment = Alignment.Left,
                                GripMode = GripMode.Visible
                            }
                        )
                    },
                    new ProportionalDockSplitter()
                    {
                        Id = "LeftSplitter",
                        Title = "LeftSplitter"
                    },
                    documentDock,
                    new ProportionalDockSplitter()
                    {
                        Id = "RightSplitter",
                        Title = "RightSplitter"
                    },
                    new ProportionalDock
                    {
                        Id = "RightPane",
                        Title = "RightPane",
                        Proportion = double.NaN,
                        Orientation = Orientation.Vertical,
                        ActiveDockable = null,
                        VisibleDockables = CreateList<IDockable>
                        (
                            new ToolDock
                            {
                                Id = "RightPaneTop",
                                Title = "RightPaneTop",
                                Proportion = double.NaN,
                                ActiveDockable = rightTopTool1,
                                VisibleDockables = CreateList<IDockable>
                                (
                                    rightTopTool1,
                                    rightTopTool2
                                ),
                                Alignment = Alignment.Right,
                                GripMode = GripMode.Visible
                            },
                            new ProportionalDockSplitter()
                            {
                                Id = "RightPaneTopSplitter",
                                Title = "RightPaneTopSplitter"
                            },
                            new ToolDock
                            {
                                Id = "RightPaneBottom",
                                Title = "RightPaneBottom",
                                Proportion = double.NaN,
                                ActiveDockable = rightBottomTool1,
                                VisibleDockables = CreateList<IDockable>
                                (
                                    rightBottomTool1,
                                    rightBottomTool2
                                ),
                                Alignment = Alignment.Right,
                                GripMode = GripMode.Visible
                            }
                        )
                    }
                )
            };

            var mainView = new MainViewModel
            {
                Id = "Main",
                Title = "Main",
                ActiveDockable = mainLayout,
                VisibleDockables = CreateList<IDockable>(mainLayout)
            };

            var root = CreateRootDock();

            root.Id = "Root";
            root.Title = "Root";
            root.ActiveDockable = mainView;
            root.DefaultDockable = mainView;
            root.VisibleDockables = CreateList<IDockable>(mainView);

            _documentDock = documentDock;

            return root;
        }

        public override void InitLayout(IDockable layout)
        {
            this.ContextLocator = new Dictionary<string, Func<object>>
            {
                [nameof(IRootDock)] = () => _context,
                [nameof(IProportionalDock)] = () => _context,
                [nameof(IDocumentDock)] = () => _context,
                [nameof(IToolDock)] = () => _context,
                [nameof(IProportionalDockSplitter)] = () => _context,
                [nameof(IDockWindow)] = () => _context,
                [nameof(IDocument)] = () => _context,
                [nameof(ITool)] = () => _context,
                ["Document1"] = () => new TestDocument(),
                ["Document2"] = () => new TestDocument(),
                ["LeftTop1"] = () => new LeftTopTool1(),
                ["LeftTop2"] = () => new LeftTopTool2(),
                ["LeftBottom1"] = () => new LeftBottomTool1(),
                ["LeftBottom2"] = () => new LeftBottomTool2(),
                ["RightTop1"] = () => new RightTopTool1(),
                ["RightTop2"] = () => new RightTopTool2(),
                ["RightBottom1"] = () => new RightBottomTool1(),
                ["RightBottom2"] = () => new RightBottomTool2(),
                ["LeftPane"] = () => _context,
                ["LeftPaneTop"] = () => _context,
                ["LeftPaneTopSplitter"] = () => _context,
                ["LeftPaneBottom"] = () => _context,
                ["RightPane"] = () => _context,
                ["RightPaneTop"] = () => _context,
                ["RightPaneTopSplitter"] = () => _context,
                ["RightPaneBottom"] = () => _context,
                ["DocumentsPane"] = () => _context,
                ["MainLayout"] = () => _context,
                ["LeftSplitter"] = () => _context,
                ["RightSplitter"] = () => _context,
                ["MainLayout"] = () => _context,
                ["Main"] = () => _context,
            };

            this.HostWindowLocator = new Dictionary<string, Func<IHostWindow>>
            {
                [nameof(IDockWindow)] = () =>
                {
                    var hostWindow = new HostWindow()
                    {
                        [!HostWindow.TitleProperty] = new Binding("ActiveDockable.Title")
                    };
                    return hostWindow;
                }
            };

            this.DockableLocator = new Dictionary<string, Func<IDockable>>
            {
            };

            base.InitLayout(layout);

            this.SetActiveDockable(_documentDock);
            this.SetFocusedDockable(_documentDock, _documentDock.VisibleDockables?.FirstOrDefault());
        }
    }
}
```

# Views

Create views.

### MainView.xaml

```XAML
<UserControl x:Class="AvaloniaDockApplication.Views.MainView"
             xmlns="https://github.com/avaloniaui"
             xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
             xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
             xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
             mc:Ignorable="d" d:DesignWidth="300" d:DesignHeight="400">
    <Grid Focusable="True">
        <ContentControl Content="{Binding CurrentView}"/>
    </Grid>
</UserControl>
```

### MainView.xaml.cs

```C#
using Avalonia.Controls;
using Avalonia.Markup.Xaml;

namespace AvaloniaDockApplication.Views
{
    public class MainView : UserControl
    {
        public MainView()
        {
            this.InitializeComponent();
        }

        private void InitializeComponent()
        {
            AvaloniaXamlLoader.Load(this);
        }
    }
}
```

### TestDocumentView.axaml

```XAML
<UserControl x:Class="AvaloniaDockApplication.Views.Documents.TestDocumentView"
             xmlns="https://github.com/avaloniaui"
             xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
             xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
             xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
             mc:Ignorable="d" d:DesignWidth="300" d:DesignHeight="400">
    <Grid Focusable="True" Background="Gray">
        <StackPanel>
            <TextBlock Text="{Binding Id}"/>
            <TextBlock Text="{Binding Title}"/>
            <TextBlock Text="{Binding Context}"/>
        </StackPanel>
    </Grid>
</UserControl>
```

### TestDocumentView.xaml.cs

```C#
using Avalonia.Controls;
using Avalonia.Markup.Xaml;

namespace AvaloniaDockApplication.Views.Documents
{
    public class TestDocumentView : UserControl
    {
        public TestDocumentView()
        {
            this.InitializeComponent();
        }

        private void InitializeComponent()
        {
            AvaloniaXamlLoader.Load(this);
        }
    }
}
```

### LeftBottomTool1View.xaml

```XAML
<UserControl x:Class="AvaloniaDockApplication.Views.Tools.LeftBottomTool1View"
             xmlns="https://github.com/avaloniaui"
             xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
             xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
             xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
             mc:Ignorable="d" d:DesignWidth="300" d:DesignHeight="400">
    <Grid Focusable="True" Background="WhiteSmoke">
        <StackPanel>
            <TextBlock Text="{Binding Id}"/>
            <TextBlock Text="{Binding Title}"/>
            <TextBlock Text="{Binding Context}"/>
        </StackPanel>
    </Grid>
</UserControl>
```

### LeftBottomTool1View.xaml.cs

```C#
using Avalonia.Controls;
using Avalonia.Markup.Xaml;

namespace AvaloniaDockApplication.Views.Tools
{
    public class LeftBottomTool1View : UserControl
    {
        public LeftBottomTool1View()
        {
            this.InitializeComponent();
        }

        private void InitializeComponent()
        {
            AvaloniaXamlLoader.Load(this);
        }
    }
}
```

### LeftBottomTool2View.xaml

```XAML
<UserControl x:Class="AvaloniaDockApplication.Views.Tools.LeftBottomTool2View"
             xmlns="https://github.com/avaloniaui"
             xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
             xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
             xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
             mc:Ignorable="d" d:DesignWidth="300" d:DesignHeight="400">
    <Grid Focusable="True" Background="WhiteSmoke">
        <StackPanel>
            <TextBlock Text="{Binding Id}"/>
            <TextBlock Text="{Binding Title}"/>
            <TextBlock Text="{Binding Context}"/>
        </StackPanel>
    </Grid>
</UserControl>
```

### LeftBottomTool2View.xaml.cs

```C#
using Avalonia.Controls;
using Avalonia.Markup.Xaml;

namespace AvaloniaDockApplication.Views.Tools
{
    public class LeftBottomTool2View : UserControl
    {
        public LeftBottomTool2View()
        {
            this.InitializeComponent();
        }

        private void InitializeComponent()
        {
            AvaloniaXamlLoader.Load(this);
        }
    }
}
```

### LeftTopTool1View.xaml

```XAML
<UserControl x:Class="AvaloniaDockApplication.Views.Tools.LeftTopTool1View"
             xmlns="https://github.com/avaloniaui"
             xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
             xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
             xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
             mc:Ignorable="d" d:DesignWidth="300" d:DesignHeight="400">
    <Grid Focusable="True" Background="WhiteSmoke">
        <StackPanel>
            <TextBlock Text="{Binding Id}"/>
            <TextBlock Text="{Binding Title}"/>
            <TextBlock Text="{Binding Context}"/>
        </StackPanel>
    </Grid>
</UserControl>
```

### LeftTopTool1View.xaml.cs

```C#
using Avalonia.Controls;
using Avalonia.Markup.Xaml;

namespace AvaloniaDockApplication.Views.Tools
{
    public class LeftTopTool1View : UserControl
    {
        public LeftTopTool1View()
        {
            this.InitializeComponent();
        }

        private void InitializeComponent()
        {
            AvaloniaXamlLoader.Load(this);
        }
    }
}
```

### LeftTopTool2View.xaml

```XAML
<UserControl x:Class="AvaloniaDockApplication.Views.Tools.LeftTopTool2View"
             xmlns="https://github.com/avaloniaui"
             xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
             xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
             xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
             mc:Ignorable="d" d:DesignWidth="300" d:DesignHeight="400">
    <Grid Focusable="True" Background="WhiteSmoke">
        <StackPanel>
            <TextBlock Text="{Binding Id}"/>
            <TextBlock Text="{Binding Title}"/>
            <TextBlock Text="{Binding Context}"/>
        </StackPanel>
    </Grid>
</UserControl>
```

### LeftTopTool2View.xaml.cs

```C#
using Avalonia.Controls;
using Avalonia.Markup.Xaml;

namespace AvaloniaDockApplication.Views.Tools
{
    public class LeftTopTool2View : UserControl
    {
        public LeftTopTool2View()
        {
            this.InitializeComponent();
        }

        private void InitializeComponent()
        {
            AvaloniaXamlLoader.Load(this);
        }
    }
}
```

### RightBottomTool1View.xaml

```XAML
<UserControl x:Class="AvaloniaDockApplication.Views.Tools.RightBottomTool1View"
             xmlns="https://github.com/avaloniaui"
             xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
             xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
             xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
             mc:Ignorable="d" d:DesignWidth="300" d:DesignHeight="400">
    <Grid Focusable="True" Background="WhiteSmoke">
        <StackPanel>
            <TextBlock Text="{Binding Id}"/>
            <TextBlock Text="{Binding Title}"/>
            <TextBlock Text="{Binding Context}"/>
        </StackPanel>
    </Grid>
</UserControl>
```

### RightBottomTool1View.xaml.cs

```C#
using Avalonia.Controls;
using Avalonia.Markup.Xaml;

namespace AvaloniaDockApplication.Views.Tools
{
    public class RightBottomTool1View : UserControl
    {
        public RightBottomTool1View()
        {
            this.InitializeComponent();
        }

        private void InitializeComponent()
        {
            AvaloniaXamlLoader.Load(this);
        }
    }
}
```

### RightBottomTool2View.xaml

```XAML
<UserControl x:Class="AvaloniaDockApplication.Views.Tools.RightBottomTool2View"
             xmlns="https://github.com/avaloniaui"
             xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
             xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
             xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
             mc:Ignorable="d" d:DesignWidth="300" d:DesignHeight="400">
    <Grid Focusable="True" Background="WhiteSmoke">
        <StackPanel>
            <TextBlock Text="{Binding Id}"/>
            <TextBlock Text="{Binding Title}"/>
            <TextBlock Text="{Binding Context}"/>
        </StackPanel>
    </Grid>
</UserControl>
```

### RightBottomTool2View.xaml.cs

```C#
using Avalonia.Controls;
using Avalonia.Markup.Xaml;

namespace AvaloniaDockApplication.Views.Tools
{
    public class RightBottomTool2View : UserControl
    {
        public RightBottomTool2View()
        {
            this.InitializeComponent();
        }

        private void InitializeComponent()
        {
            AvaloniaXamlLoader.Load(this);
        }
    }
}
```

### RightTopTool1View.xaml

```XAML
<UserControl x:Class="AvaloniaDockApplication.Views.Tools.RightTopTool1View"
             xmlns="https://github.com/avaloniaui"
             xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
             xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
             xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
             mc:Ignorable="d" d:DesignWidth="300" d:DesignHeight="400">
    <Grid Focusable="True" Background="WhiteSmoke">
        <StackPanel>
            <TextBlock Text="{Binding Id}"/>
            <TextBlock Text="{Binding Title}"/>
            <TextBlock Text="{Binding Context}"/>
        </StackPanel>
    </Grid>
</UserControl>
```

### RightTopTool1View.xaml.cs

```C#
using Avalonia.Controls;
using Avalonia.Markup.Xaml;

namespace AvaloniaDockApplication.Views.Tools
{
    public class RightTopTool1View : UserControl
    {
        public RightTopTool1View()
        {
            this.InitializeComponent();
        }

        private void InitializeComponent()
        {
            AvaloniaXamlLoader.Load(this);
        }
    }
}
```

### RightTopTool2View.xaml

```XAML
<UserControl x:Class="AvaloniaDockApplication.Views.Tools.RightTopTool2View"
             xmlns="https://github.com/avaloniaui"
             xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
             xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
             xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
             mc:Ignorable="d" d:DesignWidth="300" d:DesignHeight="400">
    <Grid Focusable="True" Background="WhiteSmoke">
        <StackPanel>
            <TextBlock Text="{Binding Id}"/>
            <TextBlock Text="{Binding Title}"/>
            <TextBlock Text="{Binding Context}"/>
        </StackPanel>
    </Grid>
</UserControl>
```

### RightTopTool2View.xaml.cs

```C#
using Avalonia.Controls;
using Avalonia.Markup.Xaml;

namespace AvaloniaDockApplication.Views.Tools
{
    public class RightTopTool2View : UserControl
    {
        public RightTopTool2View()
        {
            this.InitializeComponent();
        }

        private void InitializeComponent()
        {
            AvaloniaXamlLoader.Load(this);
        }
    }
}
```

# View Locator

Add support for `IDockable` in default `ViewLocator`.

```C#
public bool Match(object data)
{
    return data is ViewModelBase || data is IDockable;
}
```

### Final ViewLocator.cs

```C#
using System;
using Avalonia.Controls;
using Avalonia.Controls.Templates;
using AvaloniaDockApplication.ViewModels;
using Dock.Model.Core;

namespace AvaloniaDockApplication
{
    public class ViewLocator : IDataTemplate
    {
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
            return data is ViewModelBase || data is IDockable;
        }
    }
}

```

# App.xaml.cs

Create and initialize the dock factory and layout in `OnFrameworkInitializationCompleted` method.

```C#
using Avalonia;
using Avalonia.Controls.ApplicationLifetimes;
using Avalonia.Markup.Xaml;
using AvaloniaDockApplication.Models;
using AvaloniaDockApplication.ViewModels;
using AvaloniaDockApplication.Views;
using Dock.Model.Core;

namespace AvaloniaDockApplication
{
    public class App : Application
    {
        public override void Initialize()
        {
            AvaloniaXamlLoader.Load(this);
        }

        public override void OnFrameworkInitializationCompleted()
        {
            var factory = new MainDockFactory(new DemoData());
            var layout = factory.CreateLayout();
            factory.InitLayout(layout);

            var mainWindowViewModel = new MainWindowViewModel()
            {
                Factory = factory,
                Layout = layout
            };

            if (ApplicationLifetime is IClassicDesktopStyleApplicationLifetime desktopLifetime)
            {
                
                var mainWindow = new MainWindow
                {
                    DataContext = mainWindowViewModel
                };

                mainWindow.Closing += (_, _) =>
                {
                    if (layout is IDock dock)
                    {
                        if (dock.Close.CanExecute(null))
                        {
                            dock.Close.Execute(null);
                        }
                    }
                };

                desktopLifetime.MainWindow = mainWindow;

                desktopLifetime.Exit += (_, _) =>
                {
                    if (layout is IDock dock)
                    {
                        if (dock.Close.CanExecute(null))
                        {
                            dock.Close.Execute(null);
                        }
                    }
                };
            }
            else if (ApplicationLifetime is ISingleViewApplicationLifetime singleViewLifetime)
            {
                var mainView = new MainView()
                {
                    DataContext = mainWindowViewModel
                };

                singleViewLifetime.MainView = mainView;
            }
            base.OnFrameworkInitializationCompleted();
        }
    }
}
```

# Program.cs

```C#
using Avalonia;
using Avalonia.ReactiveUI;

namespace AvaloniaDockApplication
{
    class Program
    {
        public static void Main(string[] args) => BuildAvaloniaApp().StartWithClassicDesktopLifetime(args);

        public static AppBuilder BuildAvaloniaApp()
            => AppBuilder.Configure<App>()
                .UsePlatformDetect()
                .UseReactiveUI()
                .LogToTrace();
    }
}
```
