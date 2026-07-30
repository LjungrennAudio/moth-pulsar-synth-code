<!-- repo-convergence:readme-header:start -->
<!-- repo-convergence:language=FILL_ME -->
# pulsar-synth-code

<p align="center">
  <a href="https://github.com/LjungrennAudio/pulsar-synth-code/releases">
    <img src="https://img.shields.io/github/v/release/LjungrennAudio/pulsar-synth-code?color=4CAF50&label=release" alt="Release Version">
  </a>
  <a href="https://github.com/LjungrennAudio/pulsar-synth-code/blob/main/LICENSE">
    <img src="https://img.shields.io/badge/license-Hybrid-green.svg" alt="License">
  </a>
  <img src="https://img.shields.io/badge/platform-Windows%20%7C%20Linux%20%7C%20macOS-lightgrey.svg" alt="Platform">
  <a href="https://github.com/LjungrennAudio/pulsar-synth-code/actions">
    <img src="https://img.shields.io/badge/build-workflow%20not%20set-lightgrey.svg" alt="Build Status">
  </a>
</p>

[![GitHub](https://img.shields.io/badge/GitHub-LjungrennAudio%2Fpulsar-synth-code-blue?logo=github&style=flat-square)](https://github.com/LjungrennAudio/pulsar-synth-code)
![Commits](https://img.shields.io/github/commit-activity/m/LjungrennAudio/pulsar-synth-code?label=commits)
![Last Commit](https://img.shields.io/github/last-commit/LjungrennAudio/pulsar-synth-code)
![Issues](https://img.shields.io/github/issues/LjungrennAudio/pulsar-synth-code)
[![Version](https://img.shields.io/badge/version-3.1.1-blue.svg)](https://github.com/LjungrennAudio/pulsar-synth-code)
[![Platform](https://img.shields.io/badge/platform-Windows%2010%2F11-lightgrey.svg)](https://www.microsoft.com/windows)
[![Language](https://img.shields.io/badge/language-FILL_ME-blue.svg)](#)
[![Status](https://img.shields.io/badge/Status-Alpha%20Release-orange?style=flat-square)](#)

<p align="center">
  <img src="/assets/pulsar-synth-code-banner.png" width="850" alt="pulsar-synth-code Banner">
</p>
<!-- repo-convergence:readme-header:end -->

# the New Pulsar Generator (nuPG) 1.0 

at the moment works on Mac OS, Linux and Windows versions are possible in the future

1. Download SuperCollider 3.12 from: https://supercollider.github.io/releases/2021/08/02/supercollider-3.12.0
2. Install SuperCollider
3. Locate Quarks folder, it can be retreived from within SC IDE by calling Platform.userAppSupportDir
4. Create 'downloaded-quarks' if it doesn't exist and copy there Conductor folder from 'downloaded-quarks' folder in this repository. Make sure that you don't download a version of the Conductor from the web. The quark is old and no longer supported, a version included here fixes (in a dirty and hacky way) several problems of the original code
4. Run Quarks.gui in SC IDE. Locate 'miSCellaneous_lib' and 'JiTLib_Extensions' quarks and select it to be installed. You may have to manually select 'Conductor' quark in the GUI also. It will install the version we just copied into your directory. Press recompile class library (top-right corner of Quarks.gui)
5. Locate 'Extensions' folder, should be at the same level as 'downloaded-quarks', if it is not there create it.
6. Copy 'NuPG_1.0' from this repository
7. Recompile the library, CMD+Shift+L
8. Run 'nuPG_1.0_startUp.scd' you should end up with a GUI like the one below:

![alt text](https://github.com/marcinpiet/nuPG_1.0/blob/main/nuPG_1.0_ScreenShot.png?raw=true)

9. Boot the Server using 'Server' GUI at the bottom-left corner of the screen. Look at IDE's Post window for messages to see if Server boot's properly. Known problems: sample rate mismatch (fix it in the System Settings/Audio Midi Settings).
10. When Server is booted, the program is mute, you need to input (draw) data into 'pulsaret' and 'envelope' tables (middle of the screen). After this press button '[>]' next to '1' on 'TRAINS++PRESETS' GUI (top of the screen). You should hear the output!!! 
11. Explore 'MAIN' window which gives a direct control of the parameters. 
12. To activate 'GRAPHS' control press '[s]' next to '[>]' on 'TRAINS++PRESETS' GUI (top of the screen). This activates graphs reading task. You need to activate separate graph tasks on 'GRAPHS' window. Each of five graphs has a '[>]' button in the upper left corner - this activetes them. 
13. Control the speed of graph reading using a slider nect to 'GRAPHS' window. Low values = slow, High values = fast. 
14. This is work in progress (endless) ;)          
 



