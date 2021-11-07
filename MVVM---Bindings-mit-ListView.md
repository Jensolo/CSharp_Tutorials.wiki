Um eine Liste im View anzeigen zu können sind einige Dinge zu beachten.

# Erstellen einer Liste

Zunächst muss eine Liste erstellt werden. Damit diese auch durch PropertyChanged Events den View updaten kann, sollte keine `List `erstellt werden sonder eine `ObservableCollection<>`.

## Using-Direktive

Dazu muss folgender Verweis hinzugefügt werden:

    using System.Collections.ObjectModel

## Erstellen einer Item-Klasse

Da die Liste meist nicht einfach nur aus einem einzigen String besteht, muss eine Item-Klasse erstellt werden, welche die Daten eines einzigen Items beherbergt.

    public class ListItem
    {
        public ListItem(string name, string description)
        {
            Name = name;
            Description = description;
        }
        public string Name { get; set; }
        public string Description { get; set; }
    }

## Erstellen der ObservableCollection<>

Danach wird im ViewModel die entsprechende Collection erstellt. Hier ist es GANZ WICHTIG, dass diese **als Property** erstellt wird und **nicht als Feld**. Das bedeutet, dass diese sowohl `public` sein muss, als auch Accessoren wie `{ get; set; }` besitzen muss. Handelt es sich bei der gebundenen Liste nicht um eine Property, funktioniert das gesamt Binding nicht.

Dies kann dann im ViewModel so aussehen:

    public class ViewModel
    {
        public ViewModel()
        {
            list = new ObservableCollection<ListItem>();

            list.Add(new ListItem("Name 1", "Description 1"));
            list.Add(new ListItem("Name 2", "Description 2"));
            list.Add(new ListItem("Name 3", "Description 3"));
           
        }

        public ObservableCollection<ListItem> list { get; set; }
    }

## DataContext herstellen

Schließlich wird der DataContext im Window hergestellt.

    public partial class MainWindow : Window
    {
        public ViewModel vm = new ViewModel();
        
        public MainWindow()
        {
            InitializeComponent();
            this.DataContext = vm;
            //myListView.ItemsSource = vm.list;
        }
    }

# Binding in XAML herstellen

Das Binding in XAML erfolgt in zwei Stufen. Zunächst wird die gesamte Liste als ItemSource des ListViews hinterlegt. Dann werden in einem DataTemplate die einzelnen Properties des Items gebunden.

    <Window x:Class="MVVMListBinding.MainWindow"
        xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
        xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
        xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
        xmlns:local="clr-namespace:MVVMListBinding"
        mc:Ignorable="d"
        Title="MainWindow" Height="450" Width="800">
    <Grid>
        <ListView x:Name="myListView" ItemsSource="{Binding list}" Background="#444">
            <ListView.ItemTemplate>
                <DataTemplate>
                    <StackPanel Orientation="Horizontal">
                        <TextBlock Text="{Binding Name}" Foreground="#FFF" Width="200"/>
                        <TextBlock Text="{Binding Description}" Foreground="#FFF" Width="200"/>
                    </StackPanel>
                </DataTemplate>
            </ListView.ItemTemplate>
        </ListView>
    </Grid>
    </Window>
