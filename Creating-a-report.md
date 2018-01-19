Basically, report is a parser listener. It listens to its events and handles them by doing something with the parsed entry. Usually it writes entry data in some format to some destination. For instance, `TextReport`, which is included in traceUI as a built-in report, writes the data to a text file. There also could be a report, which writes data to HTML, or JSON etc.

`AbstractReport` class (in a `TraceUI.Reports` namespace) is a base class for all reports:
* it provides abstract handlers for all the `TraceParser` events,
* automatically registers them, when an instance of report is created,
* provides event for monitoring report generation progress.

To create a report, that translates data to some format:
1. Extend `AbstractReport` class.
2. Implement parser event handlers.
3. Implement `Generate` method.

When extending `AbstractReport` class, implement a constructor, that accepts at least 2 arguments: the parser and report settings.

```csharp
public class TextReport : AbstractReport
{
    public TextReport(string reportPath, TraceParser parser, ReportSettings settings) : base(parser, settings)
    {
        // Put your code here.
    }
}
```

Then implement event handlers &ndash; all of them. This way is ensured that no entry will be missed. Event handlers can obtain an entry, which has been detected by the parser, from `EventArgs` argument. This code snippet is from `TextReport.cs`:

```csharp
protected override void Parser_FetchDetected(object sender, FetchEventArgs e)
{
    FetchEntry entry = e.Value;

    SetCurrentEntry(e.Value);
    if (MustBeIncluded(entry.CursorId))
    {
        Hr();
        WriteNameAndPosition("FETCH", entry);
        WriteLine("  rows            = {0}", entry.Rows.Value.ToString());
        WriteLine("  elapsed         = {0} us", entry.Elapsed.Value.ToString());
        WriteLine("  recursive depth = {0}", entry.Depth.Value.ToString());
        WriteLine("  optimizer goal  = {0}", OptimizerGoal.ToString(entry.OptimizerGoal.Value));
    }
}
```

And finally implement the `Generate` method. This method must call `Parser.Parse()` to start parsing process. Also some preparation and finalization work goes here.

```csharp
public override void Generate()
{
    // Do some preparation work.
    // ...
    Parser.Parse();
    // Do some finalization work.
    // ...
}
```