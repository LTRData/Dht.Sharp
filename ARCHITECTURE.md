# Architecture

The [Dht.Sharp library](Dht.Sharp) is the maintained API, packaged as LTRData.Dht.Sharp. See [README.md](README.md) for usage and wiring requirements.

| Source | Responsibility |
| --- | --- |
| [DhtBase.cs](Dht.Sharp/DhtBase.cs) | Single-pin protocol, initialization and sampling intervals, pulse capture, retry and result handling. |
| [Dht11.cs](Dht.Sharp/Dht11.cs), [Dht22.cs](Dht.Sharp/Dht22.cs) | Sensor-specific temperature/humidity decoding and minimum sampling intervals. |
| [DhtReading.cs](Dht.Sharp/DhtReading.cs) | Reading and result model. |
| [PerformanceTimers.cs](Dht.Sharp/LTRLib/PerformanceTimers.cs) | Stopwatch-based high-resolution timing conversions. |
| [DHT Sample](DHT%20Sample) | Historical Windows IoT Core/UWP application requiring migration. |

The sensor uses a caller-owned open GpioPin and switches it between output and input. DhtBase coordinates request timing and synchronously polls pulse transitions; its task-returning interface also handles delays and retries. Timing depends on backend latency and OS scheduling, and does not guarantee real-time capture. Serialize reads on the same sensor. Distinguish protocol timeout/checksum failures from GPIO exceptions. A valid reading is identified by its result, not by whether its numeric values are nonzero.
