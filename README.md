# InterTune's models

From version 0.15 on, [InterTune](https://github.com/ItzSkyeYT/InterTune) downloads these the first time you use the Mixer, or the first time you have your phone sync a song's lyrics word by word. They run on your phone, and nothing about your music leaves it.

There is nothing to install here. The app gets them by itself, checks them, and takes them off your phone again when you tap Remove.

| File | Size | What it does | Made from | Licence |
|---|---|---|---|---|
| `scnet-int8-lean.ort` | 14 MB | splits a song into vocals, drums, bass and melody | [SCNet](https://github.com/starrytong/SCNet) by starrytong, in the ONNX version by audiojs | MIT |
| `beat-this-small0.ort` | 10 MB | hears a song's beats and bars | [Beat This!](https://github.com/CPJKU/beat_this), the small one, by Francesco Foscarin, Jan Schlüter and Gerhard Widmer (JKU Linz) | MIT |
| `zipa-small-int8.ort` | 71 MB | hears the sounds of the words in a voice | [ZIPA](https://github.com/lingjzhu/zipa), the small one, by Jian Zhu and others | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |

Changes: all three are converted to ONNX Runtime's own format. SCNet and ZIPA have their weights in 8 bits, and SCNet is rearranged to need less memory. None was trained further.

The licences are in `licences/`, the checksums in `SHA256SUMS`. A release here is never edited: a new model is a new release.
