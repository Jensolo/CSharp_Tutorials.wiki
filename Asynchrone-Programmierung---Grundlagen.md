# Notwendige Zuweisungen

    using System.Threading.Tasks;

# Asynchrone Task-Ausführung

Eine Methode, die asynchron ausgeführt werden soll, muss auf die folgende Art definiert werden:

    public async void Start()
    {
        await Task.Run(() =>
        {
        ...
        });
    }

Diese Methode wird dann bei einem gewöhnlichen Aufruf bereits asynchron ausgeführt:

    public partial class MainWindow : Window
    {
        ViewModel viewModel = new ViewModel();   // Exemplarische Objekterzeugung eines ViewModelobjekts
    
        public MainWindow()
        {
            InitializeComponent();
            viewModel.Start();
        }
    }

# Wait-Funktion ohne UI-Freeze

Bei Verwendung des Befehls System.Threading.Thread.Sleep(1000); würde zwar eine Wartezeit ausgeführt, allerdings kommt es während dieser Zeit zu keinem UI Update, da diese Funktion das UI blockiert. Um dies zu umgehen, wird die Methode, welche die Warte-Anweisung beinhaltet asynchron ausgeführt und dann ein await Task.Delay(1000); verwendet.

Beispiel:
        public async void Work()
        {          
            Progress = 0;
            await Task.Delay(1000);
            Progress = 25;
            await Task.Delay(1000);
            Progress = 50;
            await Task.Delay(1000);
            Progress = 75;
            await Task.Delay(1000);
            Progress = 100;
        }