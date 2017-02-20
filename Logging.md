The `Cimpress.Nancy.Logging` library adds helper methods that automatically record every transaction going through the request, response and error pipelines.

Using this is simple - implement a class extending `INancyLogger` that performs the logging actions you require. Wire up the dependency on startup and you're all set! The included logger implementation was designed for Logentries/Sumologic but this is not necessary, and any logging mechanism you choose should be sufficient.

