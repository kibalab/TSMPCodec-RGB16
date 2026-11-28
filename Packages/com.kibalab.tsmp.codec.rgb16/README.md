# TSMP Codec RGB16

TSMP 用の RGB16 codec パッケージです。RGB チャンネルを使い、Luma4 より高い payload 密度を提供します。色を鮮明に保持できるストリーム経路での使用に向いています。

## 要件

- TSMP Core: https://github.com/kibalab/TSMP-Core
- `com.kibalab.tsmp.core` 1.0.0 以降
- Unity 2022.3
- VRChat で使用する場合のみ Worlds SDK 3.9.0 以降が必要です。通常の Unity には不要です。

通常の Unity では Unity Package Manager で Core 1.0.0 以降、基本 codec の Luma4、この codec をインストールします。ローカル checkout は各 package.json を Add package from disk で追加できます。VRCSDK は不要です。UPM は Core 1.0.0 を指定し、VPM は Core 1.0.0 以降を許可します。

## 使い方

TSMP Core と一緒にこのパッケージをインストールし、Core の `Samples/TSMPController.prefab` をシーンに配置します。その後、`TSMPSetup` の Codec タブで `RGB16` を選択します。設定は自動適用され、SDK の有無で操作手順は変わりません。

新しい映像を送信するときは `rBits` と `gBits` を 1〜7、`bBits` を 1〜4 に設定してください。既定値は 4/4/4 です。v2.1.0 の Inspector では R/G に 8 を選べますが、送信側が使うチャンネル値は 24〜232 の 209 段階なので、256 個の入力値の一部が同じ色になります。既存の 8 ビット映像を再生するときは、受信側が映像ヘッダーから設定を読み取ります。

### 受信時のサンプリング

`Use Bilinear 4` は既定でオフです。対応する TSMP Core と組み合わせ、入力テクスチャが指定解像度と一致し、サンプル範囲が 4×4 のときだけ、16 点の平均を 4 回のバイリニアサンプリングで求めます。それ以外は従来どおり各点を読み取ります。
単一サンプルでも LUT を使いたい場合は `Prefer Calibration Lut` をオンにします。Refine モードは対象外です。準備マテリアルがない場合は直接読み取ります。

## リリース状態

[RGB16 2.1.0](https://github.com/kibalab/TSMPCodec-RGB16/releases/tag/v2.1.0) は受信処理を改善した正式版です。Core 1.1.0 と Luma4 1.1.0 の組み合わせ を推奨します。Core 1.0.0 も引き続き使用でき、送信フォーマットに変更はありません。

## 準備 API の互換性

このリリースには Core 1.0.0 以降 とそのコーデック準備・出力 API が必要です。コーデックをインストールする前に Core を更新してください。準備マテリアルがない場合は従来のシェーダー経路を使用できますが、互換性のない Core API を補うことはできません。

UPM は Core 1.0.0、VPM は Core >=1.0.0 を指定します。ローカル/ディスクまたは Git インストールでは、プロジェクトの依存関係に Core も直接指定してください。パッケージのメタデータだけでは UPM は GitHub から Core を取得しません。VRChat Worlds SDK は VPM のみの依存関係です。
