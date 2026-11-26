# HashCore DUCO v0.14 DUAL110 — release candidate

- Independent HashCore DUCO miner for classic ESP32; SH1107 display build.
- Two mining streams; configured 110 kH/s target per stream, combined target approximately 220 kH/s.
- ESP32 image validated structurally: six segments, checksum and appended SHA-256 pass.
- No obvious hardcoded user credentials detected by printable-string and common-token scans; this is not a guarantee against embedded or obfuscated secrets.
- Compiled `.bin` only; not a factory image. Hardware flash / accepted shares / uptime for this exact binary have not been independently established.
- Includes MIT notice for reused Duino-Coin `Counter.h`. Review the rest of the included third-party library licences before general public release.
- Does not contain the private 230 kH/s build or private C++ source.

SHA-256: `51acdc7c2d0e721ed85a0ea0f10f9faad7d5ea467a9b5a8452204cb1a5ad7a1d`
