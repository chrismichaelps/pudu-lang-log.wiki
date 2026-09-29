<p align="center">
  <img src="https://raw.githubusercontent.com/chrismichaelps/pudu-lang/dev/public/pudu-lang-short.png" alt="Pudu" width="120">
</p>

# Enrichment And Context

An enricher adds properties to every event it sees, unless the event already has one of that name — so the message's own properties win. `PuduLangLog.Enricher` builds them: `property`, `destructured`, `computed`, `from`, `when`, `atLevel`, `atSwitch`, and `all`.

`PuduLangLog.Context` holds properties for a stretch of work: `pushProperty` answers a bookmark and `restore` pops back to it; `using` pushes around one action; `clone` hands a copy to another thread. Add `Context.enricher(&context)` to the configuration.

Ready-made enrichers:

| Module | Enrichers |
| --- | --- |
| `Enrichers.Environment` | `machineName`, `environmentUserName`, `environmentName`, `environmentVariable`, `processId`, `processName`, `failureDetail` |
| `Enrichers.Masking` | `properties` hides listed names at any depth; `patterns` hides matches of regular expressions in text and failures; `sensitive` hides e-mail addresses, card numbers, and account numbers |

```pudu
module Ex04Enrichment

import Std.Io as Io
import PuduLangLog.Configuration as Configuration
import PuduLangLog.Context as Context
import PuduLangLog.Enricher as Enricher
import PuduLangLog.Enrichers.Environment as Environment
import PuduLangLog.Enrichers.Masking as Masking
import PuduLangLog as Log
import PuduLangLog.Logger as Logger
import PuduLangLog.Sinks.Memory as Memory
import PuduLangLog.Value as Value

export fn main() -> Int {
  let memory = Memory.create()
  let context = Context.create()
  let hidden = match Masking.sensitive(Masking.MASK) {
    case Ok(enricher) => enricher
    case Err(_) => Enricher.all([])
  }
  let logger = Configuration.create()
    .enrichWithProperty("Application", Value.text("Shop"))
    .enrichWith(Context.enricher(&context))
    .enrichWith(Environment.environmentName("SHOP_ENVIRONMENT"))
    .enrichWith(Enricher.atLevel(Log.Warning, Enricher.computed("Escalated", fn(event: &Log.Event) -> Log.Value { Value.bool(true) }, false)))
    .enrichWith(Masking.properties(["Password"], Masking.MASK))
    .enrichWith(hidden)
    .writeTo(Memory.sink(&memory))
    .createLogger()
  let request = Context.pushProperty(&context, "RequestId", Value.text("r-17"))
  logger.information("Signed in \{Email\} with \{Password\}", [Value.text("ada@example.org"), Value.text("hunter2")])
  let _charged = Context.using(&context, "Step", Value.text("charge"), fn() -> () {
      logger.forContext("OrderId", Value.int(42)).warning("Card \{Card\} declined", [Value.text("4111 1111 1111 1111")])
    })
  Context.restore(&context, request)
  logger.information("Outside the request", [])
  for event in Memory.events(&memory) {
    let names = event.properties.map(|property: Log.Property| property.name + "=" + Value.render(&property.value))
    let _line = Io.writeLine(names.join(" "))
  }
  Logger.close(&logger)
  0
}
```

Check it and run it:

```sh
pudu check src/Ex04Enrichment.pudu
pudu run src/Ex04Enrichment.pudu
```

Output:

```
Email="***" Password="***" Application="Shop" RequestId="r-17" EnvironmentName="Production"
Card="***" OrderId=42 Application="Shop" Step="charge" RequestId="r-17" EnvironmentName="Production" Escalated=true
Application="Shop" EnvironmentName="Production"
```

Masking runs as an enricher, so every sink — audit sinks included — receives the masked event.

## Related

- [Configuring Loggers](Configuring-Loggers)
- [Filtering And Expressions](Filtering-And-Expressions)
- [Diagnostics And Testing](Diagnostics-And-Testing)
