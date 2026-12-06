<p align="center"><a href="https://izzetemre.github.io/license-plate-reader/"><img src="install.svg" alt="Install in TheMachine" width="260" height="52"></a></p>

# License plate reader

Finds license plates on cars, buses and trucks found by TheMachine's built-in model, then reads the plate text and country. Latin-alphabet plates.

A plugin for the TheMachine smart camera app.

## Install

Tap the button above on your phone. Or open TheMachine, go to Plugins, New plugin, and paste this link:

```
https://github.com/izzetemre/license-plate-reader
```

The app shows what the plugin detects, its size and license before it downloads the model.

## Files

| File | Size | |
|---|---|---|
| `plugin.json` | | Plugin manifest |
| `model.tflite` | 10.5 MB | SHA-256 `96af89fcc6b70cf1…` |
| `reader.tflite` | 1.0 MB | SHA-256 `109e10ec033f5909…` |

## Notes

- Preview release. It has not been tested for long periods on real devices; accuracy on your camera may differ.
- Needs an app version that supports plugin format 2 (crop and reader).
- License plates can be personal data in many countries. Follow the rules where you use it.
- The plate finder is an Ultralytics YOLO model, licensed under AGPL-3.0. The plate reader is MIT licensed.

## License

AGPL-3.0, see [LICENSE](LICENSE) and [THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt).
