# traceUI
traceUI (pronounced /'treɪs ju: aɪ/) is a command-line tool which translates Oracle raw trace file into more readable format. Its primary goal is not to calculate statistics or aggregate the data from the trace file, but just present the course of events in a more readable and convenient format.

It is aimed to be used by developers to search for Oracle errors, unwanted commits or rollbacks, investigate strange application behavior. DBAs also can find it useful.

# What this tool is not
This tool is not a replacement for Oracle tkprof utility or Oracle Trace Analyzer (trcanlzr) or whatever other diagnostic tool. It is supposed to be used in conjunction with other tools.

# Origin of the project name
traceUI was meant to be a desktop UI application to view an Oracle trace file: user clicks a single line in a file, viewer parses all that cryptic text and displays it in UI. This is where the name comes from.

While implementing these features, it was concluded that UI, actally, will not help much. User has manually click every line to see its "translation". It is much better to have entire trace file translated into more user readable form (text file, HTML etc) and open it in whatever viewer. That way the translation is the UI for a trace file. Thus the name survived, but the UI has not.