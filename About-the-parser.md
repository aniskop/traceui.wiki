traceUI uses its own parser and lexer &ndash; no frameworks like ANTLR or other ones are used. This is because trace file has rather simple structure, which does not require a lot of look ups and very complex parsing. Everything is relatively straightfoward.

`TraceParser` and `TraceLexer` classes are the heart of traceUI. `TraceLexer` provides API for reading the trace file. `TraceParser` combines the tokens being read into entry object. Shortly parser's logic is described like this:

<span style="border:solid">
`TraceParser` uses `TraceLexer` to tokenize and navigate the trace file.<br/>
`TraceParser` loops through the trace file line by line until the end, detecting _entries_ on its way and raising _events_ on detection.
</span>

# Entries

traceUI treats a trace file like a sequence of entries. Entry &ndash; this is what parser produces from a trace file. Here is an example of a `PARSING IN CURSOR` entry:

```
PARSING IN CURSOR #139816334997528 len=271 dep=1 uid=0 oct=3 lid=0 tim=2673974624982 hv=3876120609 ad='6176d328' sqlid='f0h5rpzmhju11'
select SYS_CONTEXT('USERENV', 'SERVER_HOST') from dual
END OF STMT
```

`FETCH`, `EXEC`, `XCTEND` &ndash; all these and others are also entries.

Generally, each entry in a file has a structure:

```
<entry name> #<cursor id> <entry properties>
```

In the above given example:
* `PARSING IN CURSOR` is entry name.
* `139816334997528` is cursor id.
* `len=271 dep=1 uid=0 ...` are entry properties.

When parser has detected some _known_ entry name:
1. It creates an instance of the appropriate `TraceEntry` object. For instance, `FetchEntry` when `FETCH` entry has been detected.
2. Reads and fills entry properties.
3. Raises the event. For instance, `FetchDetected` event is raised when `FETCH` entry has been detected.

Word "known" means there is a `TraceEntry` class, representing an entry. If there is no class for the entry, it means that this entry is _unknown_ to the parser. In such cases parser raises `UnrecognizedDetected` event and creates an instance of `UnrecognizedEntry`, which contains the text of the entry. This way is ensured that no text is missing from original trace file, even if parser is not able to recognize the entry. All entries are in `TraceUI.Parser.Entries` namespace.

Each entry is derived from `TraceEntry` class and has this structure:
* Entry type, which is determined by the entry name, when it has been detected.
* Location in a file: absolute offset and a line range.
* Properties.

Properties are individual to each entry, although a lot of properties overlap. Each property is one of the `IntProperty`, `LongProperty`, `ULongProperty`, `StringProperty` structures. The structure has a name and a value.

# Events

Whenever the parser detects an entry, even the unrecognized one, it raises an event and pases the argument to a handler, which contains an instance of the entry been detected. Event argument has `Value` property &ndash; this is the entry, which has been detected. For instance, when `FetchEntry` has been detected, parser raises `FetchDetected` event and passes `FetchEventArgs` to a handler.

```csharp
protected virtual void OnFetchDetected(FetchEventArgs e)
{
    FetchDetected?.Invoke(this, e);
}
```

Then a handler can obtain the entry through the `Value` property:

```csharp
protected override void Parser_FetchDetected(object sender, FetchEventArgs e)
{
    FetchEntry entry = e.Value;
}
```

All the events are declared in `TraceParser` class, and all `EventArgs` are in `TraceUI.Parser.Events` namespace.