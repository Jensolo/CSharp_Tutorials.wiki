# Daten an den View übermitteln

## Notwendige Verweise

    using System.ComponentModel;

## Databinding von Properties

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

## Databinding-Inhalte updaten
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

# Mit Commands den Codebehind steuern

## Notwendige Verweise

    using System.Windows.Input;

## DelegateCommand Klasse

Der folgende Code zeigt eine recht komplexe, aber universell implementierbare DelegateCommand-Klasse. Diese ermöglicht es, die ICommand Schnittstelle so zu nutzen, dass nicht für jede Aktion ein eigenes Command geschrieben werden muss (auch bekannt als RelayCommand).

    class DelegateCommand : ICommand
    {

        // Delegate für "Execute", welches verhindern soll, dass für jeden 
        // einzelnen Button ein eigenes ICommand geschaffen werden muss
        readonly Action<object> execute;

        // Delegate für "CanExecute"
        readonly Predicate<object> canExecute;

        // Überladener Konstruktor, der entweder eine Erstellung des execute 
        // Delegates mit und ohne dem canexecute Delegate ermöglicht
        public DelegateCommand(Predicate<object> canExecute, Action<object> execute) =>
            (this.canExecute, this.execute) = (canExecute, execute);

        public DelegateCommand(Action<object> execute) : this(null, execute) { }


        // Event wird erzeugt, wenn sich der CanExecute Status geändert hat, 
        // also z.B. der Button vom deaktivieren in den aktivierten Zustand wechselt
        //
        // Hinweis: Events können immer nur in der eigenen Klasse ausgeführt werden
        public event EventHandler CanExecuteChanged;

        // Implementierung einer Public Methode, um das Event von außen erzeugen zu können.
        public void RaiseCanExecuteChanged() => this.CanExecuteChanged?.Invoke(this, EventArgs.Empty);


        // Liefert als Ergebnis, ob der Button überhaupt ausgeführt werden kann. 
        // Ist dieser z.B. deaktiviert, würde hier CanExecute == False ergeben
        public bool CanExecute(object parameter) => this.canExecute?.Invoke(parameter) ?? true;

        // Der Code der beim Klicken eines klickbaren Buttons ausgeführt werden soll
        public void Execute(object parameter) => this.execute?.Invoke(parameter);

    }