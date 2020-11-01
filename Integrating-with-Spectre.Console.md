[Spectre.Console](https://github.com/spectresystems/spectre.console) is a library that provides rich rendering capabilities for console applications by leveraging ANSI escape sequences supported by modern terminals. You can easily integrate it with CliFx.

1. Install [CliFx](https://www.nuget.org/packages/CliFx) and [Spectre.Console](https://www.nuget.org/packages/Spectre.Console) NuGet packages

2. Create an instance of `IAnsiConsole` which is bound to console instance provided by CliFx command:

```csharp
[Command]
public class TestCommand : ICommand
{
    public ValueTask ExecuteAsync(IConsole console)
    {
        var ansiConsole = AnsiConsole.Create(new AnsiConsoleSettings
        {
            Ansi = AnsiSupport.Detect,
            ColorSystem = ColorSystemSupport.Detect,
            Out = console.Output
        });

        // ...
    }
}
```

3. Use the API exposed by `ansiConsole` to render formatted content:

```csharp
[Command]
public class TestCommand : ICommand
{
    public ValueTask ExecuteAsync(IConsole console)
    {
        var ansiConsole = AnsiConsole.Create(new AnsiConsoleSettings
        {
            Ansi = AnsiSupport.Detect,
            ColorSystem = ColorSystemSupport.Detect,
            Out = console.Output
        });

        ansiConsole.MarkupLine("[bold yellow on red]Hello[/] [underline]world[/]!");

        ansiConsole.Render(new Table()
            .Border(TableBorder.Square)
            .BorderColor(Color.Red)
            .AddColumn(new TableColumn("[u]CDE[/]").Footer("EDC").Centered())
            .AddColumn(new TableColumn("[u]FED[/]").Footer("DEF"))
            .AddColumn(new TableColumn("[u]IHG[/]").Footer("GHI"))
            .AddRow("Hello", "[red]World![/]", "")
            .AddRow("[blue]Bonjour[/]", "[white]le[/]", "[red]monde![/]")
            .AddRow("[blue]Hej[/]", "[yellow]Världen![/]", "")
        );

        return default;
    }
}
```

![screenshot](https://i.imgur.com/lKpVgju.png)