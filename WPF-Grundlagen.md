# Per Button Events auslösen

Um per Button ein Event auslösen zu können muss dieses zunächst im XAML Code benannt werden, z.B.:

`<Button Content="Button" Click="OnClick" ClickMode="Release"/>`

Mögliche Click modes sind **Press**, **Hover **und **Release**.

Im Code-Behind muss die Aktion dann in der Klasse des auszuführenden Windows deklariert werden:

    public partial class MainWindow : Window
    {
        public void OnClick(object sender, RoutedEventArgs e)
        {
            MessageBox.Show("Pling!");
        }
        public MainWindow()
        {
            InitializeComponent();
        }
    }

#Window öffnen

to be filled

#Page einbinden

to be filled