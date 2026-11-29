[한국어](README.ko.md) | **English** | [日本語](README.md)

# TSMP Codec RGB16

RGB16 records TSMP symbols through RGB channels at higher density than Luma4. It can carry more payload, but it depends more on the color fidelity of the capture and broadcast path.

## Characteristics

- RGB-based 16-bit TSMP symbols
- Higher data density than Luma4
- RGB16 and variable channel-bit decode paths
- Best for stream paths that preserve sharp color values
- Automatically discovered in the `TSMPSetup` Codec tab

## Requirements

- TSMP Core: https://github.com/kibalab/TSMP-Core
- `com.kibalab.tsmp.core` 1.2.0-beta.1
- `com.kibalab.tsmp.codec.luma4` 1.1.1-beta.1
- Unity 2022.3
- VRChat Worlds SDK 3.9.0 or newer only for VRChat; not required in ordinary Unity

## Installation

Add the VPM repository in VRChat Creator Companion.

```text
https://vpm.kiba.red/index.json
```

Enable **Show Pre-Release Packages** in VCC Settings → Packages and install RGB16 2.2.0-beta.1. VPM installs the required beta dependencies listed above.

For ordinary Unity, use Unity Package Manager's **Add package from disk** to install Core 1.2.0-beta.1, Luma4 1.1.1-beta.1, and RGB16 2.2.0-beta.1 from their respective `package.json` files.

## Usage

1. Add `Packages/com.kibalab.tsmp.core/Samples/TSMPController.prefab` from the Core package to your scene.
2. Open the Codec tab in `TSMPSetup` and select `RGB16` from the automatically discovered codecs.
3. Setup prepares the codec and its materials automatically in both ordinary Unity and VRChat. No conversion menu is needed.

For new transmissions, set `rBits` and `gBits` to 1–7 and `bBits` to 1–4. The default is 4/4/4. The v2.1.0 Inspector allows 8 for R or G, but the encoder maps those 256 input levels onto 209 channel values from 24 to 232. Some inputs therefore produce the same color. When playing an existing 8-bit recording, the receiver reads its settings from the video header.

## Release Status

[RGB16 2.2.0-beta.1](https://github.com/kibalab/TSMPCodec-RGB16/releases/tag/v2.2.0-beta.1) limits new transmissions to 7 bits per R/G channel and can receive existing 8-bit recordings. The previous stable release is [RGB16 2.1.0](https://github.com/kibalab/TSMPCodec-RGB16/releases/tag/v2.1.0).

## License

MIT License. Copyright (c) 2026 KIBA_Labs.

## Preparation API compatibility

This release requires Core 1.2.0-beta.1 and its codec preparation/output APIs. Update Core before installing this codec. Missing preparation materials can select the legacy shader path, but cannot compensate for an incompatible Core API.

Both UPM and VPM require the exact beta versions listed above. For a local or Git install, specify Core and Luma4 directly in the Unity project's dependencies. The VRChat Worlds SDK remains a VPM-only dependency.
