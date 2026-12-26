# ADIOS

**ADIOS** is a small Windows shutdown / restart timer: choose what should happen — shut down, restart or sleep —
set a delay in minutes and seconds, and ADIOS counts down and does it. You can make it beep every second before
the action if you want a last warning.

![Platform](https://img.shields.io/badge/platform-Windows-10%2F11-0078D4)
![License](https://img.shields.io/badge/license-MIT-green)

## Screenshot

![ADIOS](screenshot.png)

## Features

- **Shut down, restart or sleep** after a delay you choose (minutes + seconds).
- **Cancel** at any time before the timer fires.
- **Beep every second** (optional) while counting down.
- **Single instance** — starting ADIOS again brings the existing window forward instead of opening a second timer.
- **Remembers its settings** in `ADIOS.ini` next to the program.
- **Native, tiny and fast** — a small C++ Win32 program with GDI+ drawing and the Windows dark title bar.

## Download

Grab **`ADIOS.rar`** from the [Releases](https://github.com/mudoss/ADIOS/releases) page, extract `ADIOS.exe` and run it.

## Notes

- The interface text of this app is Turkish.
- A pending shutdown is a normal Windows shutdown request (`SetSuspendState` / exit Windows); the timer lives in
  the running ADIOS window — if you close ADIOS, the countdown is cancelled.
- Only the compiled program is available for this app — no source code is included in this repository.
- Independent project; not affiliated with Microsoft.

## License

[MIT](LICENSE) — free to use, modify and redistribute.
