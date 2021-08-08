# Notwendige Verweise

    using System.ComponentModel;

# Databinding

Sämtliche Properties eines Controls können per Databinding an einen Code-Behind gebunden werden. Dazu muss der Wert dieses Control-Properties z.B. wie folgt angegeben werden:

    <TextBox Text="{Binding txtContent}" />

Im Code-Behind muss dann der DataContext korrekt mit dem Objekt oder der Klasse verbunden werden, der die Daten bereit hält:

    DataContext = viewModel;

Eine passende Klasse könnte dann so aussehen:

    public class ViewModel
    {
        public string txtContent
        { get; set; }
        
        public ViewModel()
        {
            txtContent = "Hello World!";
        }
    }

Implementierung in MainWindow

    public partial class MainWindow : Window`
         {
             ViewModel viewModel = new ViewModel();
    
            public MainWindow()
            {
                InitializeComponent();
                DataContext = viewModel;
                viewModel.Start();
            }
         }
