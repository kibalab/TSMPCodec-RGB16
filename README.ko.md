**한국어** | [English](README.en.md) | [日本語](README.md)

# TSMP Codec RGB16

RGB16은 RGB 채널을 사용해 TSMP 심볼을 더 높은 밀도로 기록하는 코덱입니다. Luma4보다 더 많은 payload를 담을 수 있지만, 캡처/송출 경로의 색상 보존 품질에 더 민감합니다.

## 특징

- RGB 기반 16-bit 계열 TSMP 심볼
- Luma4보다 높은 데이터 밀도
- 채널 비트 배분을 사용하는 RGB16/variable decode 경로 포함
- 선명한 색상 보존이 가능한 화면 송출 경로에 적합
- `TSMPSetup` Codec 탭에서 자동 검색

## 요구 사항

- TSMP Core: https://github.com/kibalab/TSMP-Core
- `com.kibalab.tsmp.core` 1.2.0-beta.1
- `com.kibalab.tsmp.codec.luma4` 1.1.1-beta.1
- Unity 2022.3
- VRChat에서 사용할 때만 Worlds SDK 3.9.0 이상 필요. 일반 Unity에는 SDK가 필요하지 않습니다.

## 설치

VRChat Creator Companion에서 VPM 저장소를 추가합니다.

```text
https://vpm.kiba.red/index.json
```

VCC의 Settings → Packages에서 **Show Pre-Release Packages**를 켜고 RGB16 2.2.0-beta.1을 선택합니다. VPM이 위에 명시된 베타 의존성도 설치합니다.

일반 Unity에서는 Unity Package Manager의 **Add package from disk**로 Core 1.2.0-beta.1, Luma4 1.1.1-beta.1, RGB16 2.2.0-beta.1의 `package.json`을 차례로 추가합니다.

## 사용 방법

1. Core 패키지의 `Packages/com.kibalab.tsmp.core/Samples/TSMPController.prefab`을 씬에 배치합니다.
2. `TSMPSetup`의 Codec 탭에서 자동 검색된 `RGB16`을 선택합니다.
3. 일반 Unity와 VRChat 모두 같은 방식으로 코덱과 머티리얼을 자동 준비합니다. 별도 변환 메뉴는 필요하지 않습니다.

새 영상을 송신할 때는 `rBits`와 `gBits`에 1부터 7까지, `bBits`에 1부터 4까지의 값을 사용합니다. 기본값은 4/4/4입니다. v2.1.0 Inspector에서는 R/G에 8을 선택할 수 있지만, 송신기가 쓰는 채널 값이 24부터 232까지 총 209개여서 256개 입력값 중 일부가 같은 색으로 기록됩니다. 기존 8비트 영상을 재생할 때는 수신기가 영상 헤더에서 설정을 읽습니다.

## 배포 상태

[RGB16 2.2.0-beta.1](https://github.com/kibalab/TSMPCodec-RGB16/releases/tag/v2.2.0-beta.1)에서는 새 송신의 R/G를 채널당 7비트까지 허용하며 기존 8비트 영상을 수신합니다. 이전 정식판은 [RGB16 2.1.0](https://github.com/kibalab/TSMPCodec-RGB16/releases/tag/v2.1.0)입니다.

## 라이선스

MIT License. Copyright (c) 2026 KIBA_Labs.

## 준비 API 호환성

이 버전은 Core 1.2.0-beta.1의 코덱 준비·출력 API가 필요합니다. 코덱을 설치하기 전에 Core를 업데이트하세요. 준비 머티리얼이 없으면 기존 셰이더 경로를 사용할 수 있지만, 호환되지 않는 Core API를 대신하지는 못합니다.

UPM과 VPM 모두 위에 명시된 베타 버전을 요구합니다. 로컬 또는 Git 설치 시 프로젝트 의존성에 Core와 Luma4를 직접 지정하세요. VRChat Worlds SDK는 VPM에서만 의존합니다.
