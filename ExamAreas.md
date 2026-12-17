# Exam Areas · C# i RatMan

[E26-arket](62413courseInfo/Exam%20Areas/Examination%20areas-E26.pdf) angiver syv områder. Her er de delt op i 17 emner med WPF som projektets frontend. Spørgsmålene er formuleret til øvelse.

| Område | Hop til et kort svar |
| --- | --- |
| 1 · Objektorientering | [1. OOP](#1-oop) |
| 2 · Fejl og data | [2. Exceptions](#2-exceptions) · [3. Collections](#3-collections) · [4. Generic types](#4-generic-types) |
| 3 · Metoder og typer | [5. Delegates](#5-delegates) · [6. Events](#6-events) · [7. Advanced type construction](#7-advanced-type-construction) |
| 4 · Frontend | [8. WPF](#8-wpf) |
| 5 · .NET og metadata | [9. .NET assemblies](#9-net-assemblies) · [10. Type reflection](#10-type-reflection) · [11. Late binding](#11-late-binding) · [12. Attribute programming](#12-attribute-programming) |
| 6 · Afvikling | [13. AppDomains](#13-appdomains) · [14. Multithreading](#14-multithreading) · [15. Parallel programming](#15-parallel-programming) |
| 7 · Dataadgang | [16. EF Core](#16-ef-core) · [17. LINQ](#17-linq) |

**Øv dig** ved at svare højt på overskriften og derefter vise én linje i projektet. Kodeblokkene er korte eksempler eller uddrag. Filnavnene linker til de konkrete linjer i RatMan.

## 1. OOP

[Objektorienteret programmering](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/object-oriented/) samler tilstand og adfærd i objekter. I RatMan holder en `GameSession` styr på point og bestemmer, hvornår spilleren får dem.

```csharp
var game = new GameSession(new BoardSize(8, 10), new GridPosition(4, 2));
game.RequestDirection(Direction.Right);
game.Advance(TimeSpan.FromMilliseconds(350));
Console.WriteLine(game.Score);
```

**I RatMan** kalder spillet `CollectFoodAtPlayer()` ved ankomst til et felt. Hvis der er mad, fjernes den, og scoren opdateres i samme metode. Se [GameSession.cs:207](src/RatMan.Game/GameSession.cs#L207) og [GameSession.cs:115](src/RatMan.Game/GameSession.cs#L115).

### Hvad er forskellen på en klasse, et objekt og en konstruktør?

En [klasse](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/types/classes) beskriver, hvilke data og metoder dens objekter har. Et objekt er en konkret instans. I `new GameSession(maze)` initialiserer konstruktøren en ny spilrunde. Se [MainViewModel.cs:70](src/RatMan.App/ViewModels/MainViewModel.cs#L70) og [GameSession.cs:33](src/RatMan.Game/GameSession.cs#L33).

### Hvad er de fire grundprincipper i OOP?

| Princip | Kort svar | Vis i RatMan |
| --- | --- | --- |
| Indkapsling | Objektet styrer, hvordan dets tilstand må ændres. | `Score { get; private set; }` kan læses udefra, men kun ændres i `GameSession`. [GameSession.cs:29](src/RatMan.Game/GameSession.cs#L29) |
| Abstraktion | En kontrakt beskriver, hvad man kan bede om, og skjuler detaljerne. | `ICatTargetStrategy.Target(...)` lover at returnere et målfelt. [Cat.cs:21](src/RatMan.Game/Cat.cs#L21) |
| [Arv](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/object-oriented/inheritance) | En afledt klasse overtager medlemmer fra en basisklasse. | `GameViewModel` arver `Title` fra `ScreenViewModel`. [GameViewModel.cs:8](src/RatMan.App/ViewModels/GameViewModel.cs#L8) og [ScreenViewModel.cs:13](src/RatMan.App/ViewModels/ScreenViewModel.cs#L13) |
| [Polymorfi](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/object-oriented/polymorphism) | Det samme kald kan give forskellig adfærd afhængigt af objektets type. | `Target(...)` giver spillerens felt for Blinky og et felt foran spilleren for Pinky. [Cat.cs:55](src/RatMan.Game/Cat.cs#L55) |

### Hvorfor bruger kattene Strategy og et interface?

En strategi er en udskiftelig algoritme bag en fælles kontrakt. I jagttilstand kalder spillet `Target(...)` for hver kat. Strategien afgør, hvilket felt katten går efter.

```csharp
ICatTargetStrategy strategy = CatTargets.For(cat.Kind);
GridPosition target = strategy.Target(cat, player, blinky.Position, size);
```

**I RatMan** vælger [Cat.cs:43](src/RatMan.Game/Cat.cs#L43) strategien. Spillet gemmer én pr. kattetype i [GameSession.cs:11](src/RatMan.Game/GameSession.cs#L11). Strategien vælger **målet**, og `CatNavigator` vælger **retningen** i [GameSession.cs:306](src/RatMan.Game/GameSession.cs#L306).

### Hvad er forskellen på et interface og en abstrakt klasse?

Et [interface](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/types/interfaces) definerer en kontrakt. En [abstrakt klasse](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/abstract) kan rumme fælles tilstand og kode. Den kan ikke instantieres direkte. En klasse kan implementere flere interfaces og arve fra én klasse. Sammenlign [Cat.cs:21](src/RatMan.Game/Cat.cs#L21) med [ScreenViewModel.cs:5](src/RatMan.App/ViewModels/ScreenViewModel.cs#L5).

### Hvad betyder public, private, protected og internal?

`public` giver adgang udefra, `private` begrænser adgangen til typen, `protected` giver også adgang i afledte klasser, og `internal` giver adgang i samme assembly. Se `public` og `private set` i [GameSession.cs:29](src/RatMan.Game/GameSession.cs#L29), `protected` i [ScreenViewModel.cs:7](src/RatMan.App/ViewModels/ScreenViewModel.cs#L7) og `internal` i [Cat.cs:5](src/RatMan.Game/Cat.cs#L5).

### Hvad er forskellen på overloading og overriding?

**Overloading** giver samme navn flere parameterlister, som de to konstruktører i [GameSession.cs:33](src/RatMan.Game/GameSession.cs#L33) og [GameSession.cs:64](src/RatMan.Game/GameSession.cs#L64). **Overriding** betyder, at en afledt klasse bruger `override` til at give et [`virtual`](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/virtual)- eller `abstract`-medlem sin egen implementering. Se `OnStartup` i [App.xaml.cs:8](src/RatMan.App/App.xaml.cs#L8).

### Hvad betyder sealed?

En [`sealed`](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/sealed) klasse kan ikke have underklasser. I [Cat.cs:3](src/RatMan.Game/Cat.cs#L3) er `Cat` forseglet. Kattenes forskellige jagtregler ligger i strategierne.

### Hvad er komposition?

Arv udtrykker *er en*, mens komposition udtrykker *har en*. En `Cat` har et `ActorMotion`-objekt, som holder styr på bevægelsen. `Player` bruger samme type. Se [Cat.cs:13](src/RatMan.Game/Cat.cs#L13) og [Player.cs:10](src/RatMan.Game/Player.cs#L10).

### Hvad betyder static?

Et [`static`](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/static)-medlem tilhører typen. En statisk metode kan kaldes uden at oprette et objekt. En instansmetode som `game.Advance(...)` arbejder på en bestemt spilrunde.

```csharp
var target = CatTargets.Ahead(new GridPosition(5, 5), Direction.Right);
// target er (5, 7)
```

**I RatMan** beregner `Ahead` et målfelt ud fra sine argumenter. Den særlige regel for `Up` giver (3, 3) fra samme startfelt. Se [Cat.cs:37](src/RatMan.Game/Cat.cs#L37) og [CatBehaviorTests.cs:9](tests/RatMan.Tests/CatBehaviorTests.cs#L9).

### Hvad er forskellen på const, readonly og init?

- [`const`](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/const) er en konstant, som compileren kender. Se `MaximumDimension = 100` i [MazeDefinition.cs:10](src/RatMan.Game/MazeDefinition.cs#L10).
- [`readonly`](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/readonly) tillader tildeling til feltet ved deklaration eller i den tilhørende konstruktør. Indholdet af en `readonly Dictionary` kan stadig ændres. Se [GameSession.cs:7](src/RatMan.Game/GameSession.cs#L7) og [GameSession.cs:118](src/RatMan.Game/GameSession.cs#L118).
- `init` tillader, at en property sættes under initialisering. `new GameRules { StartingLives = 5 }` giver fem liv ved start. Standardværdien er tre i [GameRules.cs:12](src/RatMan.Game/GameRules.cs#L12).

## 2. Exceptions

En [exception](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/exceptions/) er et objekt, der beskriver en fejl. `throw` kaster fejlen, `try` afgrænser koden, og en passende `catch` håndterer den. `finally` bruges til oprydning, også ved fejl.

```csharp
try
{
    var board = new BoardSize(0, 10);
}
catch (ArgumentOutOfRangeException ex)
{
    Console.WriteLine(ex.ParamName); // rows
}
```

**I RatMan** afviser [BoardSize.cs:7](src/RatMan.Game/BoardSize.cs#L7) en ugyldig størrelse med det samme. Ved indlæsning giver en manglende highscorefil en tom liste, mens ugyldig JSON giver en `InvalidDataException` med den oprindelige fejl som `InnerException`. Se [FileHighScoreRepository.cs:24](src/RatMan.App/Persistence/FileHighScoreRepository.cs#L24) og [FileHighScoreRepository.cs:43](src/RatMan.App/Persistence/FileHighScoreRepository.cs#L43).

### Hvad er forskellen på throw og throw ex?

Inde i en `catch` genkaster `throw;` fejlen med det oprindelige stacktrace. `throw ex;` starter stacktracet igen ved genkastet. Hvis du vil give ekstra kontekst, kan du pakke fejlen ind som i [FileHighScoreRepository.cs:45](src/RatMan.App/Persistence/FileHighScoreRepository.cs#L45).

### Hvad gør using, Dispose og garbage collection?

[`using`](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/statements/using) sørger for, at `Dispose()` bliver kaldt, når man forlader blokken. [Garbage collectoren](https://learn.microsoft.com/en-us/dotnet/standard/garbage-collection/fundamentals) frigiver senere hukommelse fra objekter, der ikke længere kan nås. I [FileHighScoreRepository.cs:60](src/RatMan.App/Persistence/FileHighScoreRepository.cs#L60) sørger `using var fileLock = ...` for, at fillåsen frigives, også ved tidlig `return`.

## 3. Collections

En [collection](https://learn.microsoft.com/en-us/dotnet/standard/collections/) samler flere værdier. Jeg vælger typen efter, om jeg skal slå op, undgå dubletter eller bevare en rækkefølge.

```csharp
var tile = new GridPosition(4, 3);
var food = new Dictionary<GridPosition, FoodKind> { [tile] = FoodKind.Steroid };
if (food.TryGetValue(tile, out FoodKind kind))
    Console.WriteLine(kind); // Steroid
```

| Type | Hvornår bruger jeg den? | Eksempel |
| --- | --- | --- |
| `List<T>` | Når listen skal kunne vokse, og rækkefølgen betyder noget. | `errors.Add(...)` i [MazeDefinition.cs:21](src/RatMan.Game/MazeDefinition.cs#L21) |
| `Dictionary<TKey, TValue>` | Når jeg vil finde en værdi ud fra en nøgle. | Spillerens position er nøglen til madtypen i [GameSession.cs:115](src/RatMan.Game/GameSession.cs#L115). |
| `HashSet<T>` | Når hvert element kun må optræde én gang. | `visited.Add(next)` giver `false` for et allerede besøgt felt i [BoardTopology.cs:40](src/RatMan.Game/BoardTopology.cs#L40). |
| `Queue<T>` | Først ind, først ud (FIFO). | Spillet bruger breddesøgning og behandler felter i den rækkefølge, de blev opdaget. [BoardTopology.cs:35](src/RatMan.Game/BoardTopology.cs#L35) |
| `Stack<T>` | Sidst ind, først ud (LIFO). | En mulig fortryd-funktion i baneeditoren kunne bruge `Push` og `Pop`. |

### Hvordan virker foreach og yield return?

`foreach` bruger en enumerator, der går videre med `MoveNext()` og læser elementet via `Current`. Med [`yield return`](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/statements/yield) kan en iterator levere ét element ad gangen. WPF-testen finder underliggende kontroller på den måde i [FoodViewTests.cs:101](tests/RatMan.Tests/FoodViewTests.cs#L101).

## 4. Generic types

En [generisk type](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/types/generics) har en eller flere typeparametre. Med `List<T>` kan samme listekode bruges til mange typer, mens compileren kontrollerer, hvad der må lægges i hver liste.

```csharp
var path = new List<GridPosition>();
path.Add(new GridPosition(2, 3));
// path.Add("2,3");  // Compilefejl, fordi listen kræver GridPosition.
```

**I RatMan** binder `Dictionary<GridPosition, FoodKind>` nøgle og værdi til to bestemte typer i [GameSession.cs:7](src/RatMan.Game/GameSession.cs#L7). Den generiske **metode** `SetProperty<T>` bruger samme kode til både `int` og `string` i [ObservableObject.cs:15](src/RatMan.App/Mvvm/ObservableObject.cs#L15) og [GameViewModel.cs:76](src/RatMan.App/ViewModels/GameViewModel.cs#L76).

### Hvad betyder where T?

En [typebegrænsning](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/generics/constraints-on-type-parameters) som `where T : ICatTargetStrategy` kræver, at `T` opfylder kattestrategiens kontrakt. Så kan metoden kalde `Target` på en værdi af typen `T`. RatMans `SetProperty<T>` har ingen sådan begrænsning.

### Hvad er boxing og unboxing?

[Boxing](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/types/boxing-and-unboxing) pakker en værdi ind i et objekt. Unboxing henter værdien ud som den oprindelige værditype.

```csharp
object boxed = Direction.Right;            // Boxing
Direction direction = (Direction)boxed;  // Unboxing
```

**I RatMan** modtager `ICommand.Execute` et `object?`. `MoveCommand` afviser den forkerte type med `if (parameter is not Direction direction) return;`. Efter tjekket er `direction` en udpakket værdi. Se [GameViewModel.cs:139](src/RatMan.App/ViewModels/GameViewModel.cs#L139) og [GameViewModel.cs:42](src/RatMan.App/ViewModels/GameViewModel.cs#L42).

## 5. Delegates

En [delegate](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/delegates/) er en type, der beskriver en metodes signatur. En delegate-instans kan gemme og kalde en eller flere metoder, der passer til signaturen. Den minder om en funktionspointer i C/C++. Her kan `Callback` pege på en metode, der tager en `string` og returnerer `void`.

```csharp
public delegate void Callback(string message);

public static class Demo
{
    static void Print(string message) => Console.WriteLine(message);

    public static void Run()
    {
        Callback handler = Print;  // Gem metoden
        handler("Hej RatMan");     // Kald metoden
    }
}
```

**I RatMan** sendes `viewModel.Advance` som argument uden parenteser i [GameView.xaml.cs:21](src/RatMan.App/Views/GameView.xaml.cs#L21). `RenderingClock` gemmer metoden som `Action<TimeSpan>` og kalder den med tiden siden sidste billede, dog højst 100 ms som standard. Se [RenderingClock.cs:10](src/RatMan.App/Animation/RenderingClock.cs#L10) og [RenderingClock.cs:66](src/RatMan.App/Animation/RenderingClock.cs#L66).

### Hvad er Action, Func, Predicate og en lambda?

En [lambda](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/lambda-expressions) er en anonym funktion skrevet med `=>`. Her gemmes tre lambdaer i indbyggede delegate-typer.

```csharp
Action<int> show = score => Console.WriteLine(score);  // returnerer void
Func<int, int> doubleScore = score => score * 2;        // sidste type er returtypen
Predicate<int> valid = score => score >= 0;            // returnerer bool
```

**I RatMan** bruger [RelayCommand.cs:7](src/RatMan.App/Mvvm/RelayCommand.cs#L7) `Action<object?>` til at udføre en kommando og `Predicate<object?>` til at afgøre, om den må køre. [AsyncRelayCommand.cs:6](src/RatMan.App/Mvvm/AsyncRelayCommand.cs#L6) bruger `Func<Task>` til asynkront arbejde.

## 6. Events

Et [event](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/events/) lader et objekt give abonnenter besked. En delegate beskriver, hvilke metoder der passer. Med `event` kan andre klasser tilmelde og afmelde metoder, mens den klasse, der erklærer eventet, styrer, hvornår det udløses.

```csharp
var game = new GameSession(new BoardSize(8, 10), new GridPosition(4, 2));
void ShowPoints(FoodCollection food) => Console.WriteLine(food.Points);

game.FoodCollected += ShowPoints;  // Tilmeld
game.RequestDirection(Direction.Right);
game.Advance(TimeSpan.FromMilliseconds(350)); // Samler mad op og udskriver 1
game.FoodCollected -= ShowPoints;  // Afmeld
```

**I RatMan** erklærer [GameSession.cs:28](src/RatMan.Game/GameSession.cs#L28) `event Action<FoodCollection>? FoodCollected`. I [GameSession.cs:128](src/RatMan.Game/GameSession.cs#L128) kalder `FoodCollected?.Invoke(collected)` kun de tilmeldte metoder, hvis der er abonnenter.

### Hvor bruges et event hele vejen fra afsender til modtager?

`GameViewModel` udløser `RoundCompleted`, når runden slutter. `MainViewModel` abonnerer og starter kontrollen af highscoren. Så behøver spilvisningen ikke kende reglerne for lagring. Se [GameViewModel.cs:171](src/RatMan.App/ViewModels/GameViewModel.cs#L171) og [MainViewModel.cs:73](src/RatMan.App/ViewModels/MainViewModel.cs#L73).

### Hvorfor afmelde en event handler?

En langlivet afsender kan holde abonnenten i live via delegaten. `RenderingClock` tilmelder `OnRendering` med `+=` i [RenderingClock.cs:40](src/RatMan.App/Animation/RenderingClock.cs#L40) og fjerner den igen med `-=` i [RenderingClock.cs:51](src/RatMan.App/Animation/RenderingClock.cs#L51).

## 7. Advanced type construction

Med fx records, indexere og operatorer kan jeg bestemme, hvordan værdier af en type sammenlignes og tilgås. I RatMan er en position en [`readonly record struct`](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/types/records), så to positioner med samme række og kolonne er lige.

```csharp
var a = new GridPosition(5, 5);
var b = a with { Column = 7 };                // Ny værdi, a er stadig (5, 5)
Console.WriteLine(b == new GridPosition(5, 7)); // True
```

**I RatMan** er værdilighed vigtig, fordi et nyberegnet felt skal kunne findes som nøgle i spillets dictionary over mad. Se [GridPosition.cs:3](src/RatMan.Game/GridPosition.cs#L3) og [GameSession.cs:115](src/RatMan.Game/GameSession.cs#L115).

### Hvad er forskellen på en class, struct og record?

Ved tildeling af en [`struct`](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/struct) kopieres værdien. For en `class` kopieres referencen, så to variabler kan pege på samme objekt. `record` giver bl.a. genereret værdilighed. `BoardSize` er en record-klasse, og `GridPosition` er en record-struct. Se [BoardSize.cs:3](src/RatMan.Game/BoardSize.cs#L3) og [GridPosition.cs:3](src/RatMan.Game/GridPosition.cs#L3).

### Hvad er en extension method?

En [extension method](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/extension-methods) er en statisk metode, som kan kaldes på en værdi med punktum. `this` foran første parameter angiver den type, metoden udvider.

```csharp
Direction a = Direction.Left.Opposite();
Direction b = Directions.Opposite(Direction.Left); // Samme resultat, Right
```

**I RatMan** definerer [GameRules.cs:32](src/RatMan.Game/GameRules.cs#L32) metoden. I [CatNavigator.cs:35](src/RatMan.Game/CatNavigator.cs#L35) bruges den til at undgå, at en jagende kat vender om, hvis der er et andet valg.

### Hvad er en indexer, en operator og en anonym type?

| Begreb | Kort forklaring og kode | Relation til RatMan |
| --- | --- | --- |
| [Indexer](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/indexers/) | Giver adgang med `[]`. En egen type kan definere fx `public int this[int i] => scores[i];` | `strategies[cat.Kind]` bruger en dictionarys indexer. [GameSession.cs:306](src/RatMan.Game/GameSession.cs#L306) |
| [Operator overloading](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/operator-overloading) | En type kan definere, hvad fx `+` eller `==` betyder for dens værdier. | Compileren genererer `==` for `GridPosition`. `position == maze.PlayerSpawn` bruger den i [Food.cs:31](src/RatMan.Game/Food.cs#L31). |
| [Anonym type](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/types/anonymous-types) | `var cell = new { Row = 2, Column = 3 };` opretter et objekt uden en navngivet klasse i kildekoden. | `FromMaze` samler banedata i et anonymt objekt før beregning af banens id. [HighScores.cs:12](src/RatMan.App/Persistence/HighScores.cs#L12) |

## 8. WPF

[Windows Presentation Foundation](https://learn.microsoft.com/en-us/dotnet/desktop/wpf/overview/) er et .NET-framework til grafiske Windows-programmer. I RatMan beskriver XAML skærmen, og [data binding](https://learn.microsoft.com/en-us/dotnet/desktop/wpf/data/) forbinder kontrollerne med properties i en ViewModel.

```xml
<TextBlock Text="{Binding Score}" />
<Button Content="Replay" Command="{Binding ReplayCommand}" />
```

```csharp
public int Score
{
    get => score;
    private set => SetProperty(ref score, value);
}
```

### Hvordan kommer et point fra spillet ud på skærmen i MVVM?

1. **Model** ændrer spillets score i [GameSession.cs:119](src/RatMan.Game/GameSession.cs#L119).
2. **ViewModel** kopierer scoren i [GameViewModel.cs:153](src/RatMan.App/ViewModels/GameViewModel.cs#L153). Når værdien ændres, udløser `SetProperty` eventet `PropertyChanged` via `INotifyPropertyChanged`. Se [GameViewModel.cs:76](src/RatMan.App/ViewModels/GameViewModel.cs#L76) og [ObservableObject.cs:23](src/RatMan.App/Mvvm/ObservableObject.cs#L23).
3. **View** viser den nye værdi gennem `{Binding Score}` i [GameView.xaml:140](src/RatMan.App/Views/GameView.xaml#L140). WPF finder som udgangspunkt `Score` på elementets `DataContext`.

### Hvad gør ICommand?

[`ICommand`](https://learn.microsoft.com/en-us/dotnet/desktop/wpf/advanced/commanding-overview) kobler en brugerhandling til kode. `CanExecute` afgør, om handlingen er tilladt, og `Execute` udfører den. Replay kræver, at runden er slut, og at highscoren ikke er ved at blive behandlet. Se [GameView.xaml:215](src/RatMan.App/Views/GameView.xaml#L215), [GameViewModel.cs:46](src/RatMan.App/ViewModels/GameViewModel.cs#L46) og [RelayCommand.cs:18](src/RatMan.App/Mvvm/RelayCommand.cs#L18).

### Hvad betyder partial?

[`partial`](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/partial-classes-and-methods) lader compileren samle flere deklarationer til én type. I [GameView.xaml.cs:8](src/RatMan.App/Views/GameView.xaml.cs#L8) bliver C#-koden til `GameView` samlet med den kode, WPF genererer fra [GameView.xaml:1](src/RatMan.App/Views/GameView.xaml#L1).

## 9. .NET assemblies

En [assembly](https://learn.microsoft.com/en-us/dotnet/standard/assembly/) er en kompileret .NET-enhed, fx `RatMan.Game.dll`. Den indeholder et manifest, metadata om typerne, typisk IL-kode og eventuelle ressourcer. Et namespace grupperer navne, mens en assembly er en enhed, .NET kan indlæse.

```csharp
Console.WriteLine(typeof(GameSession).Assembly.GetName().Name); // RatMan.Game
Console.WriteLine(typeof(GameViewModel).Assembly.GetName().Name); // RatMan
```

**I RatMan** refererer appen til spilbiblioteket og pakker `Classic.maze` ind som en ressource i [RatMan.App.csproj:14](src/RatMan.App/RatMan.App.csproj#L14). [FileMazeRepository.cs:30](src/RatMan.App/Persistence/FileMazeRepository.cs#L30) åbner banen direkte fra appens assembly.

## 10. Type reflection

[Reflection](https://learn.microsoft.com/en-us/dotnet/fundamentals/reflection/reflection) lader et program undersøge typer og deres medlemmer under kørsel. `typeof(GameSession)` bruger et typenavn. `game.GetType()` giver objektets faktiske type.

```csharp
Type type = typeof(GameSession);
var property = type.GetProperty(nameof(GameSession.Score));
Console.WriteLine(property?.PropertyType.Name); // Int32
```

**I RatMan-testen** finder [FoodViewTests.cs:83](tests/RatMan.Tests/FoodViewTests.cs#L83) det private felt `renderingClock` med `GetField` og `BindingFlags.Instance | BindingFlags.NonPublic`. Det gør testen følsom over for omdøbning af feltet.

## 11. Late binding

Ved [late binding](https://learn.microsoft.com/en-us/dotnet/fundamentals/reflection/dynamically-loading-and-using-types) afgøres det under kørsel, hvilket medlem der skal bruges. Med [`dynamic`](https://learn.microsoft.com/en-us/dotnet/csharp/advanced-topics/interop/using-type-dynamic) udsætter C# kontrollen af kaldet. En stavefejl i medlemsnavnet opdages derfor først, når koden kører.

```csharp
dynamic board = new BoardSize(8, 10);
Console.WriteLine(board.Rows); // 8
// board.Rwos ville give en fejl under kørsel.
```

**I RatMan-testen** bruges reflection til opslaget. [FoodViewTests.cs:83](tests/RatMan.Tests/FoodViewTests.cs#L83) finder feltet ved navn, og [FoodViewTests.cs:85](tests/RatMan.Tests/FoodViewTests.cs#L85) læser det med `field.GetValue(view)`. `dynamic` ovenfor er et separat eksempel.

### Hvordan skelner jeg mellem reflection, late binding og polymorfi?

**Reflection** kan fortælle, hvilke medlemmer der findes. **Late binding** vælger medlemmet under kørsel. Ved **polymorfi** kender compileren allerede kontrakten `ICatTargetStrategy.Target`, og objektets type afgør, hvilken implementering der kører. Se [GameSession.cs:306](src/RatMan.Game/GameSession.cs#L306).

## 12. Attribute programming

En [attribut](https://learn.microsoft.com/en-us/dotnet/csharp/advanced-topics/reflection-and-attributes/) tilføjer metadata til fx en klasse, en metode eller en parameter. Compileren eller et værktøj kan læse oplysningerne og bruge dem til at styre adfærden.

```csharp
[DataTestMethod]
[DataRow(Direction.Right, 5, 7)]
[DataRow(Direction.Up, 3, 3)]
public void PinkyTarget(Direction direction, int row, int column)
{
    var actual = CatTargets.Ahead(new GridPosition(5, 5), direction);
    Assert.AreEqual(new GridPosition(row, column), actual);
}
```

**I RatMan** kører MSTest samme Pinky-test med fire forskellige retninger i [CatBehaviorTests.cs:8](tests/RatMan.Tests/CatBehaviorTests.cs#L8). Eksemplet viser to af dem. I appen får `[CallerMemberName]` compileren til at indsætte navnet på den property, som kalder `SetProperty` i [ObservableObject.cs:15](src/RatMan.App/Mvvm/ObservableObject.cs#L15).

## 13. AppDomains

Et [Application Domain](https://learn.microsoft.com/en-us/dotnet/core/porting/net-framework-tech-unavailable) er en mekanisme i .NET Framework til at isolere kode inden for samme proces. Moderne .NET har ét standarddomæne pr. proces og understøtter ikke oprettelse af flere AppDomains.

```csharp
var domain = AppDomain.CurrentDomain;
Console.WriteLine(domain.FriendlyName);
Console.WriteLine(domain.GetAssemblies().Length); // Antal indlæste assemblies
```

**I RatMan** kører WPF-appen på .NET 10 i [RatMan.App.csproj:5](src/RatMan.App/RatMan.App.csproj#L5). Appen og spilbiblioteket er separate assemblies i samme domæne. Til separat indlæsning af plugins kunne jeg bruge [`AssemblyLoadContext`](https://learn.microsoft.com/en-us/dotnet/core/dependency-loading/understanding-assemblyloadcontext). Til egentlig procesisolering ville jeg starte en separat proces.

## 14. Multithreading

En [tråd](https://learn.microsoft.com/en-us/dotnet/standard/threading/using-threads-and-threading) er et selvstændigt forløb af instruktioner i en proces. Flere tråde kan arbejde samtidigt og dele hukommelse. WPF-kontroller skal som hovedregel tilgås fra den tråd, der oprettede dem.

```csharp
var thread = new Thread(() => Console.WriteLine("Arbejder"));
thread.Start();
thread.Join(); // Den kaldende tråd venter, til arbejdet er færdigt
```

**I RatMan-testen** opretter [FoodViewTests.cs:23](tests/RatMan.Tests/FoodViewTests.cs#L23) en tråd til WPF. [FoodViewTests.cs:75](tests/RatMan.Tests/FoodViewTests.cs#L75) sætter tråden til STA (Single-Threaded Apartment), starter den og venter højst 30 sekunder.

### Hvad er forskellen på Thread, Task og async/await?

En `Thread` udfører kode. En `Task` repræsenterer en operation, som kan blive færdig senere. [`await`](https://learn.microsoft.com/en-us/dotnet/csharp/asynchronous-programming/async-scenarios) lader en `async`-metode give kontrollen tilbage, mens den venter. Det kræver ikke i sig selv en ny tråd.

```csharp
string json = await File.ReadAllTextAsync(path);
```

**I RatMan** kan programmet vente på highscorefilen uden at blokere UI-tråden. Se [FileHighScoreRepository.cs:23](src/RatMan.App/Persistence/FileHighScoreRepository.cs#L23).

### Hvad er en race condition, og hvad gør SemaphoreSlim?

En race condition opstår, når rækkefølgen af samtidige operationer kan ændre resultatet. Hvis to kald læser samme highscoreliste og derefter gemmer hver sin version, kan den ene score gå tabt.

```csharp
await gate.WaitAsync();
try { await SaveScoreAsync(); }
finally { gate.Release(); }
```

**I RatMan** tillader [`SemaphoreSlim(1, 1)`](https://learn.microsoft.com/en-us/dotnet/api/system.threading.semaphoreslim) ét kald ad gangen pr. filsti i processen. Hele forløbet med at læse, ændre og gemme er beskyttet. Se [FileHighScoreRepository.cs:54](src/RatMan.App/Persistence/FileHighScoreRepository.cs#L54), [FileHighScoreRepository.cs:61](src/RatMan.App/Persistence/FileHighScoreRepository.cs#L61) og [FileHighScoreRepository.cs:90](src/RatMan.App/Persistence/FileHighScoreRepository.cs#L90).

## 15. Parallel programming

[Parallel programmering](https://learn.microsoft.com/en-us/dotnet/standard/parallel-programming/data-parallelism-task-parallel-library) deler arbejde op i uafhængige dele, der kan køre samtidig på flere kerner. Det er især nyttigt ved tunge beregninger. Asynkron filadgang handler primært om at undgå at blokere under ventetid.

```csharp
// Mulig udvidelse, hvis mange baner skal valideres på én gang
var errors = new IReadOnlyList<string>[mazes.Length];
Parallel.For(0, mazes.Length, i => errors[i] = mazes[i].Validate());
```

**I RatMan** validerer `Validate()` én bane pr. kald i [MazeDefinition.cs:19](src/RatMan.Game/MazeDefinition.cs#L19). Eksemplet forudsætter uafhængige baner og lader hver iteration skrive til sin egen plads. Projektet bruger ikke `Parallel.For` her.

### Er Task.WhenAll det samme som Parallel.For?

`Task.WhenAll` returnerer en `Task`, der afsluttes, når alle de angivne tasks er færdige. Den garanterer ikke parallel udførelse. [HighScoreRepositoryTests.cs:78](tests/RatMan.Tests/HighScoreRepositoryTests.cs#L78) sætter ti gemmeforsøg i gang og kontrollerer bagefter, at alle ti resultater er bevaret.

## 16. EF Core

[Entity Framework Core](https://learn.microsoft.com/en-us/ef/core/) er en ORM (Object-Relational Mapper). Den kan knytte C#-objekter til rækker i en database. En `DbContext` holder styr på ændringer, `DbSet<T>` giver adgang til en type entiteter, og `SaveChangesAsync()` gemmer ændringerne.

```csharp
// Mulig databaseversion med en konfigureret DbContext og en ny ScoreRow-entitet
db.Scores.Add(entry);
await db.SaveChangesAsync();

var top = await db.Scores
    .Where(s => s.LayoutId == layoutId)
    .OrderByDescending(s => s.Score)
    .Take(10)
    .ToListAsync();
```

**I RatMan** gemmes highscores som JSON i [FileHighScoreRepository.cs:78](src/RatMan.App/Persistence/FileHighScoreRepository.cs#L78). Projektet bruger ikke EF Core. En databaseversion kunne implementere `IHighScoreRepository` fra [HighScores.cs:60](src/RatMan.App/Persistence/HighScores.cs#L60) og gives til `MainViewModel` i [MainViewModel.cs:20](src/RatMan.App/ViewModels/MainViewModel.cs#L20).

### Hvad gør AsNoTracking?

Ved en forespørgsel med [`AsNoTracking()`](https://learn.microsoft.com/en-us/ef/core/querying/tracking) gemmer konteksten ikke ændringsoplysninger om de hentede entiteter. Det passer til en highscoreliste, der kun skal vises.

## 17. LINQ

[LINQ](https://learn.microsoft.com/en-us/dotnet/csharp/linq/) står for Language Integrated Query. Jeg kan bruge C# til at filtrere med `Where`, omforme med `Select` og sortere med `OrderBy` eller `OrderByDescending`.

```csharp
int[] scores = [8, 25, 3, 12];
var top = scores.Where(s => s >= 10)
                .OrderByDescending(s => s)
                .Take(2)
                .ToArray(); // [25, 12]
```

**I RatMan** sorterer `HighScoreRules.Top` efter faldende score og tager de ti bedste i [HighScores.cs:40](src/RatMan.App/Persistence/HighScores.cs#L40). [MainViewModel.cs:58](src/RatMan.App/ViewModels/MainViewModel.cs#L58) bruger `Where` til at finde spilbare baner.

### Hvad betyder deferred execution?

Ved [udskudt udførelse](https://learn.microsoft.com/en-us/dotnet/standard/linq/deferred-execution-lazy-evaluation) beskriver fx `Where` en forespørgsel, der først gennemløber data, når resultatet læses. `ToArray()` gennemløber sekvensen med det samme og gemmer resultatet.

```csharp
var scores = new List<int> { 8, 25 };
var query = scores.Where(s => s >= 10);
scores.Add(12);
Console.WriteLine(string.Join(", ", query)); // 25, 12
```

### Hvad er forskellen på IEnumerable og IQueryable?

- [`IEnumerable<T>`](https://learn.microsoft.com/en-us/dotnet/csharp/linq/standard-query-operators/) beskriver en sekvens, som fx `foreach` kan gennemløbe. I [HighScores.cs:40](src/RatMan.App/Persistence/HighScores.cs#L40) arbejder LINQ på objekter i hukommelsen.
- [`IQueryable<T>`](https://learn.microsoft.com/en-us/ef/core/querying/) beskriver forespørgslen som et udtryk, en udbyder kan oversætte. I EF Core-eksemplet kan en databaseudbyder omsætte filtrering, sortering og begrænsning til SQL.

**Kan jeg bruge LINQ uden EF Core?** Ja. RatMan læser data fra JSON og finder de ti bedste scorer med LINQ to Objects.
