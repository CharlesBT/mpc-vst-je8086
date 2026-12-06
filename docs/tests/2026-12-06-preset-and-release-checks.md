# Preset and release checks

Source baseline before the 2.2.30 migration: `1d30ae903b47aec7a2097dc363555a4a0f166954`.

## STA-03, CNT-02

The earlier ARM64 engine harness reported Pass for restoring the saved preset, falling back from an invalid image and selecting another preset. The recorded patch matches the engine and harness changes in this commit. The reviewed ARM64 module SHA-256 was `dc7afb1597e8691e6de2e52da51d0c5c9e84749d559cdd082447692eae3a7948`.

The combined source tree was not retested in the MPC application for this publication. These results apply to the individual checks and artifacts described above.
