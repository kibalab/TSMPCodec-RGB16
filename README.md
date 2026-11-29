[한국어](README.ko.md) | [English](README.en.md) | **日本語**

# TSMP Codec RGB16

RGB16 は RGB チャンネルを使い、Luma4 より高い密度で TSMP シンボルを記録する codec です。より多くの payload を扱えますが、キャプチャや配信経路の色再現性に強く依存します。

## 特徴

- RGB ベースの 16-bit TSMP シンボル
- Luma4 より高いデータ密度
- RGB16 と variable channel-bit のデコード経路
- 色を鮮明に保持できるストリーム経路に適合
- `TSMPSetup` の Codec タブで自動検出

## 要件

- TSMP Core: https://github.com/kibalab/TSMP-Core
- `com.kibalab.tsmp.core` 1.2.0-beta.1
- `com.kibalab.tsmp.codec.luma4` 1.1.1-beta.1
- Unity 2022.3
- VRChat で使用する場合のみ Worlds SDK 3.9.0 以降が必要です。通常の Unity には不要です。

## インストール

VRChat Creator Companion で VPM リポジトリを追加します。

```text
https://vpm.kiba.red/index.json
```

VCC の Settings → Packages で **Show Pre-Release Packages** を有効にし、RGB16 2.2.0-beta.1 を選びます。上記のベータ依存パッケージも VPM がインストールします。

通常の Unity では、Unity Package Manager の **Add package from disk** で Core 1.2.0-beta.1、Luma4 1.1.1-beta.1、RGB16 2.2.0-beta.1 の `package.json` を順に追加します。

## 使い方

1. Core パッケージの `Packages/com.kibalab.tsmp.core/Samples/TSMPController.prefab` をシーンに配置します。
2. `TSMPSetup` の Codec タブで自動検出された `RGB16` を選択します。
3. 通常の Unity と VRChat の両方で codec と material が自動準備されます。変換メニューは不要です。

新しい映像を送信するときは `rBits` と `gBits` を 1〜7、`bBits` を 1〜4 に設定してください。既定値は 4/4/4 です。v2.1.0 の Inspector では R/G に 8 を選べますが、送信側が使うチャンネル値は 24〜232 の 209 段階なので、256 個の入力値の一部が同じ色になります。既存の 8 ビット映像を再生するときは、受信側が映像ヘッダーから設定を読み取ります。

## リリース状態

[RGB16 2.2.0-beta.1](https://github.com/kibalab/TSMPCodec-RGB16/releases/tag/v2.2.0-beta.1)では新規送信時の R/G は各 7 ビットまでで、既存の 8 ビット映像も受信できます。直前の正式版は [RGB16 2.1.0](https://github.com/kibalab/TSMPCodec-RGB16/releases/tag/v2.1.0) です。

## ライセンス

MIT License. Copyright (c) 2026 KIBA_Labs.

## 準備 API の互換性

このリリースには Core 1.2.0-beta.1 のコーデック準備・出力 API が必要です。コーデックをインストールする前に Core を更新してください。準備マテリアルがない場合は従来のシェーダー経路を使用できますが、互換性のない Core API を補うことはできません。

UPM と VPM はどちらも上記のベータ版を指定します。ローカルまたは Git からインストールする場合は、プロジェクトの依存関係に Core と Luma4 を直接指定してください。VRChat Worlds SDK は VPM のみの依存関係です。
