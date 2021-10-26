# Notwendige Verweise

    using System.ComponentModel;

# Databinding von Properties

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

# Databinding-Inhalte updaten
Man stößt relativ schnell an das Problem, dass die Inhalte nach Start des Programmes nicht mehr geupdated werden, wenn lediglich das Databinding definiert wird. Um dies zu ermöglichen muss das INotifyPropertyChanged Interface genutzt werden.
Dazu muss zunächst der Klasse das Interface per Vererbung zugewiesen werden:

    public class ViewModel : INotifyPropertyChanged
    {
    ...
    }

Folgender Code muss zudem immer in der ViewModel-Klasse hinterlegt werden, damit die passenden Methoden und Events für das Updaten vorhanden sind:

    public class ViewModel : INotifyPropertyChanged
    {
        public string txtContent
        { get; set; }
        
        public ViewModel()
        {
            txtContent = "Hello World!";
        }
    
        //Needed for INotifyPropertyChanged Interface:
    
        public event PropertyChangedEventHandler PropertyChanged;
        private void OnPropertyRaised(string propertyname)
        {
            if (PropertyChanged != null)
            {
                PropertyChanged(this, new PropertyChangedEventArgs(propertyname));
            }
        }
    }

Um nun dem DataContext mitzuteilen, dass sich eine Property geändert hat und geupdated werden sollte, muss die Methode OnPropertyRaised(propertyname) ausgeführt werden. Hier in der Klasse ViewModel z.B. so:

        public void Update()
        {
            txtContent = "Hallo Welt";
            OnPropertyRaised("txtContent");
        }