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