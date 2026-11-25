1) Private variables can have " _ " to define a private variable without having to check it's original access modifier.

2) To create a project that will implement a DB, it doesn't need to be an api. It can just be a normal console application. The api architecture is an industry standard for the full stack applications such like the ones with a frontend which send a http request that needs to have an api in order to send the request to the api and manipulate the data.

3) To use Entity Framework it's not necessary to create an asp.net web api application, but only import the dependency.

4) In C#, to create projects, the standard architecture is to create an empty solution, and then add the different projects (layers).

5) When creating an empty solution architecture, separating each layer into class libraries is a great practice, because it divides the components of the application based on their role. By doing this, the "responsibility separation" practice is implemented. The parts which will work together need to have a reference from the class library they're using.

6) The usage of `break` or `continue` is not unique for the `switch` statement. This keyword applies to the `for`, `foreach`, `while` and `do-while` structures by allowing an iteration to stop at some point chosen by the developer. For example:

```c#
for (int i = 0; i < 10; i++) { 
	if (i == 5) { 
		break; // Here the iteration stops and jumps out of the iteration 
	} 
    Console.WriteLine(i); 
}
```

RESULT: `0, 1, 2, 3, 4`

Also the keyword `continue` can be used too for skipping elements. The keyword `continue` is useful to control the iteration flow, and make it skip a element, to then proceed to the iteration. 

For example:

```c#
using System;

class Program {
    public static void Main(string[] args) {
        int i = 0;
        
        while (i < 10) {
            i++;
        	if (i == 5) { 
        		continue; // Here the iteration stops and jumps out of the iteration
        	} 
        	Console.WriteLine(i);
        }
    }
}
```

RESULT: `1, 2, 3, 4, 6, 7, 8, 9, 10`

This two keywords not only apply to `for` structures, but to all of the looping structures.

7) If you do not explicitly declare an access modifier, C# falls back to safe, restrictive defaults depending on where the code is written

- **Class/Struct Members:** Default to **`private`** (e.g., fields, methods, properties inside a class).
- **Top-level Types:** Classes, interfaces, and structs declared directly inside a namespace default to **`internal`**.
- **Interface Members:** Default to **`public`** because their core purpose is to expose functionality to implementing classes. 

7) When creating desktop applications that use a visual interface, do not write the code inside the `MainWindow` class. Each view holds a class behind that inherits from `Window` class who helps to create the view. Instead, create a new class for the base one named Model after the original name: `MainViewModel`. If for example you create a view for settings configuration named `SettingsWindow` then now you need to create another class named: `SettingsViewModel`. Each windows (_View_) has it's own independent class (_ViewModel_). This design pattern is called **Model-View-ViewModel**. The good practice consists on implementing dependency injection, from the class that contains the logic, to the MainView class.

### 1. Model-View-ViewModel (MVVM)

When creating desktop applications that use a visual interface, do not write the code inside the MainWindow class. Each view holds a class behind that inherits from Window class who helps to create the view. Instead, create a new class for the base one named Model after the original name: MainViewModel. If for example you create a view for settings configuration named SettingsWindow then now you need to create another class named: SettingsViewModel. Each windows (View) has it's own independent class (ViewModel). This design pattern is called **Model-View-ViewModel**.

C#

```
// View: MainWindow.xaml.cs
public partial class MainWindow : Window
{
    public MainWindow()
    {
        InitializeComponent();
        DataContext = new MainViewModel();
    }
}

// ViewModel: MainViewModel.cs
public class MainViewModel
{
    public string Title { get; set; } = "Desktop Application";
}
```

### 2. Dependency Injection

When wiring dependencies across components, do not instantiate services or classes directly inside your ViewModel or View constructors using the `new` keyword. Direct instantiation tightly couples your classes to concrete implementations, making them rigid and untestable. Instead, declare dependencies as interface parameters in class constructors and register them with a central container. If for example `SettingsViewModel` needs access to local storage, inject an `ISettingsRepository` interface into its constructor rather than instantiating `XmlSettingsRepository` directly. Each class receives its required services from the outside. This design pattern is called **Dependency Injection**.

C#

```
public interface ISettingsRepository
{
    Task SaveSettingsAsync(Settings settings);
}

public class SettingsViewModel
{
    private readonly ISettingsRepository _settingsRepository;

    public SettingsViewModel(ISettingsRepository settingsRepository)
    {
        _settingsRepository = settingsRepository;
    }
}
```

### 3. Asynchronous Programming

When executing long-running operations or I/O tasks, do not run blocking synchronous calls directly on the main user interface thread. Executing heavy computations, network requests, or disk access synchronously freezes the graphical interface, making the application unresponsive. Instead, execute long-running operations asynchronously using non-blocking asynchronous patterns that yield control back to the UI thread. If for example your application fetches user records, execute `await repository.GetDataAsync()` instead of calling `repository.GetData()`. The UI thread remains completely responsive during execution. This concurrency pattern is called **Asynchronous Programming**.

C#

```
public class MainViewModel
{
    private readonly IDataRepository _repository;

    public async Task LoadUserRecordsAsync()
    {
        var records = await _repository.GetDataAsync();
        UserRecords = records;
    }
}
```

### 4. Command Pattern

When handling user interactions like button clicks, do not attach code logic directly to event handlers in the View code-behind file. Writing event handlers in the code-behind tightly couples the View to specific UI events and prevents automated testing. Instead, expose command objects from your ViewModel and bind your UI control actions directly to these commands. If for example a user clicks a Save button, bind the button's `Command` property to a `SaveCommand` property inside `SettingsViewModel`. Each user action triggers a command in the ViewModel. This design pattern is called **Command Pattern**.

C#

```
public class SettingsViewModel
{
    public ICommand SaveCommand { get; }

    public SettingsViewModel(ISettingsRepository settingsRepository)
    {
        SaveCommand = new RelayCommand(async () => await settingsRepository.SaveSettingsAsync(_settings));
    }
}
```

XML

```
<Button Content="Save" Command="{Binding SaveCommand}" />
```

### 5. Observer Pattern via Data Binding

When updating values displayed on screen, do not manually modify UI element properties from your application logic. Explicitly setting control values from code bypasses data synchronization and leads to inconsistent UI states. Instead, expose properties in your ViewModel and implement change notification events that notify the View whenever a value updates. If for example a user updates their username, change the `Username` property in `MainViewModel` and raise a change notification so the View updates automatically. This design pattern is called **Observer Pattern via Data Binding**.

C#

```
public class MainViewModel : INotifyPropertyChanged
{
    private string _username;
    public event PropertyChangedEventHandler PropertyChanged;

    public string Username
    {
        get => _username;
        set
        {
            if (_username != value)
            {
                _username = value;
                PropertyChanged?.Invoke(this, new PropertyChangedEventArgs(nameof(Username)));
            }
        }
    }
}
```

### 6. Repository Pattern

When retrieving or saving application data, do not write database queries, HTTP calls, or file I/O directly inside ViewModel classes. Mixing presentation logic with data persistence violates the single responsibility principle and makes storage infrastructure difficult to modify. Instead, create dedicated repository or service classes that encapsulate data operations behind abstract interfaces. If for example your application needs to persist settings, delegate that operation to an `ISettingsService` implementation rather than writing file operations in `SettingsViewModel`. This design pattern is called **Repository Pattern**.

C#

```
public interface ISettingsService
{
    Task SaveAsync(Settings settings);
}

public class XmlSettingsService : ISettingsService
{
    private readonly string _filePath = "config.xml";

    public async Task SaveAsync(Settings settings)
    {
        using var stream = File.Create(_filePath);
        await JsonSerializer.SerializeAsync(stream, settings);
    }
}
```

### 7. Global Exception Handling

When managing application stability, do not let unhandled runtime errors crash the application unexpectedly. Allowing uncaught exceptions to terminate the process results in lost state, unhandled resource leaks, and poor user experience. Instead, register global exception handlers at the application entry point to intercept unhandled errors, log diagnostic data, and gracefully alert the user. If for example a background thread encounters a network failure, capture the exception using the application dispatcher's error handler before it terminates the application. This error handling strategy is called **Global Exception Handling**.

C#

```
public partial class App : Application
{
    protected override void OnStartup(StartupEventArgs e)
    {
        base.OnStartup(e);

        this.DispatcherUnhandledException += (sender, args) =>
        {
            LogService.LogError(args.Exception);
            MessageBox.Show("An unexpected error occurred.", "Error", MessageBoxButton.OK, MessageBoxImage.Error);
            args.Handled = true;
        };
    }
}
```

### 8 dotnet new list

