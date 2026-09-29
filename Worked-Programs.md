<p align="center">
  <img src="https://raw.githubusercontent.com/chrismichaelps/pudu-lang/dev/public/pudu-lang-short.png" alt="Pudu" width="120">
</p>

# Worked Programs

Every chapter's program is a complete module. Create a project, install the package, save a program under `src/`, and run it:

```sh
pudu init log-book
cd log-book
pudu install @chrismichaelps/pudu-lang-log@0.1.0
pudu run src/Ex01First.pudu
```

| Program | Chapter |
| --- | --- |
| `src/Ex01First.pudu` | [Getting Started](Getting-Started) |
| `src/Ex02Events.pudu` | [Writing Events](Writing-Events) |
| `src/Ex03Configuring.pudu` | [Configuring Loggers](Configuring-Loggers) |
| `src/Ex04Enrichment.pudu` | [Enrichment And Context](Enrichment-And-Context) |
| `src/Ex05Filtering.pudu` | [Filtering And Expressions](Filtering-And-Expressions) |
| `src/Ex06Formatting.pudu` | [Formatting Output](Formatting-Output) |
| `src/Ex07Sinks.pudu` | [Sinks](Sinks) |
| `src/Ex08Settings.pudu` | [Settings](Settings) |
| `src/Ex09Web.pudu` | [Web, Timing, And Bridge](Web-Timing-And-Bridge) |
| `src/Ex10Diagnostics.pudu` | [Diagnostics And Testing](Diagnostics-And-Testing) |

The repository's `examples/` directory holds more programs — `QuickStart`, `Settings`, `Filtering`, `Files`, `Masking`, and `Routing` — which the continuous integration runs on every change.

## Related

- [Home](Home)
- [Reference Index](Reference-Index)
