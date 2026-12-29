# Pandora's String

The free demo of Pandora's Box, a modular synthesizer built around physical modeling, by [thoughtForm](https://thoughtformmusic.com).

It includes strings you can bow, pluck or strike, a modeled piano, a classic synth voice and a set of effects. MPE controllers are supported.

## Download

Get the latest installer from the **[Releases page](https://github.com/max1975/PandorasString/releases/latest)**.

| System | File | Includes |
|---|---|---|
| Windows | `PandorasString-1.0.5-Windows-Setup.exe` | VST3, standalone app |
| macOS 10.15 or newer (Intel and Apple silicon) | `PandorasString-1.0.5.pkg` | AU, VST3, standalone app |
| Linux x86_64 (beta) | `PandorasString-1.0.5-Linux-x86_64.tar.xz` | VST3, standalone app |

You don't need the "Source code" downloads that GitHub adds to each release. They hold only this page.

## Install

### Windows

Needs a 64-bit processor with AVX2 (most PCs made from 2014 on).

1. Run the setup file.
2. Windows may say "Windows protected your PC" and name an unknown publisher, because the installer is not code-signed. Choose **More info**, then **Run anyway**.
3. Rescan plug-ins in your DAW.

### macOS

1. Open the `.pkg` and follow the steps.
2. Restart your DAW. Logic checks the new Audio Unit the first time.

### Linux (beta)

Tested very little on real Linux audio hardware and DAWs. Needs Ubuntu 22.04 or a distribution of similar age, X11 or XWayland with OpenGL, and ALSA or JACK.

```
tar -xf PandorasString-1.0.5-Linux-x86_64.tar.xz
cd PandorasString-1.0.5-Linux-x86_64
./install.sh
```

`README.txt` in the folder lists the libraries to install if any are missing.

## Feedback

Please use the feedback button in the synth's Settings. There's no need to include system or DAW information, the report does that automatically. It would be nice to know what controller(s) you're using, though.

Copyright thoughtForm. All rights reserved.
