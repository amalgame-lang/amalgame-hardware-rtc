# amalgame-hardware-rtc

Portable **real-time clock** drivers for Amalgame over [`amalgame-hal`](https://github.com/amalgame-lang/amalgame-hal). Keep wall-clock time across power cuts with a battery-backed I²C RTC — the high-accuracy **DS3231** (TCXO ±2 ppm, on-die thermometer) or the classic **DS1307**. Both share the same `DateTime` Read/Set API and run on the Raspberry Pi backend and future MCU backends.

```sh
amc package add hardware-rtc
```

```amalgame
import Amalgame.Hardware          // I2c (Pi backend)
import Amalgame.Hardware.Rtc

let rtc = new Ds3231(new I2c(1))

// set once (battery keeps it): 2026-06-03 14:30:00, Wednesday(3)
rtc.Set(new DateTime(2026, 6, 3, 14, 30, 0, 3))

// then read whenever:
let now = rtc.Now()
Console.WriteLine(now.ToString())                 // "2026-06-03 14:30:00"
Console.WriteLine(String_FromFloat(rtc.Temperature()) + " C")
```

| Class | API |
|-------|-----|
| `DateTime` | `year/month/day/hour/minute/second/weekday`, `ToString()` |
| `Ds3231` | `Now() -> DateTime`, `Set(DateTime)`, `Temperature() -> float`, `At(addr)` |
| `Ds1307` | `Now() -> DateTime`, `Set(DateTime)` |

`weekday` is 1..7 with a user-chosen origin (the chip just stores it). Time is 24-hour; years 2000..2099. The DS3231 thermometer has ¼-°C resolution.

Part of the **Amalgame.Hardware** family — write a driver once, run it on Raspberry Pi today and bare-metal MCU tomorrow. Apache-2.0.
