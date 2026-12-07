# Build and validation

Use the .NET 10 SDK. From the repository root:

```sh
dotnet build Dht.Sharp/Dht.Sharp.csproj -c Debug -f net10.0
```

The current library targets net8.0, net9.0 and net10.0; build the relevant targets directly. Debug avoids automatic Release packaging; LocalNuGetPath controls package output. The historical UWP sample uses old APIs and cannot consume the current library targets. Do not infer a supported full-solution build.

Use controlled pulse/byte data to validate checksums, signed temperature decoding, timing conversions and timeout/result handling where practical. Actual timing tests need a supported GPIO backend, correctly wired DHT11/DHT22 sensor and appropriate access permissions. Record sensor, board, OS/backend and scheduling conditions; verify sampling intervals, retries and failure handling. Report builds/tests actually performed and untested hardware.
