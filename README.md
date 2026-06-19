# Dragonshire

> **Farm. Defend. Slay the Dragon.**  
> 서울대학교 프로그래밍 방법론 2026 Spring Team 20 게임 프로젝트

![C++](https://img.shields.io/badge/C%2B%2B-Project-00599C?style=flat-square&logo=cplusplus)
![SFML](https://img.shields.io/badge/SFML-Rendering-8CC445?style=flat-square)
![Windows](https://img.shields.io/badge/Windows-x64-0078D6?style=flat-square&logo=windows)
![Course](https://img.shields.io/badge/SNU-Programming%20Methodology-0F4C81?style=flat-square)
![Result](https://img.shields.io/badge/Result-Top%203%20%2F%2024%20Teams-gold?style=flat-square)

**Dragonshire**는 농장 경영, 마을 성장, 전투, 장비 파밍, 날씨와 시간 시스템을 하나의 루프로 엮은 2D 픽셀 아트 농장 마을 시뮬레이터입니다.  
플레이어는 Dragonshire의 영주가 되어 작물을 재배하고, 생산품을 가공하고, 장비를 강화하며, 마을을 습격하는 몬스터를 막고, 최종적으로 드래곤을 쓰러뜨려야 합니다.

본 프로젝트는 **서울대학교 프로그래밍 방법론 문태섭 교수님 분반**에서 진행한 팀 프로젝트이며, 총 **24팀 중 상위 3팀**에 선정되어 **Bonus Point**를 받은 작품입니다.

---

## 주요 특징

### 농장 경영과 생산 체인

- 밀, 당근, 토마토, 호박부터 Mana Berry, Frost Lily, Dragon Fruit까지 다양한 작물 재배
- Mill, Bakery, Winery, Dairy 등 생산 건물을 통한 가공품 제작
- Storehouse를 통한 대량 보관 및 인벤토리 관리
- 날씨와 시간에 영향을 받는 성장 루프

### 마을 성장 시스템

- Town Hall에서 마을 및 건물 업그레이드
- Farm, Pen, Stable, 생산 건물 등 주요 시설의 단계별 성장
- 업그레이드에 따라 상점 품목, 이동 효율, 생산 효율, 후반 콘텐츠가 확장

### 전투와 장비 파밍

- 근접 무기, 방어구, 마법석을 조합하는 장비 시스템
- 물리 공격과 마법 공격을 모두 고려해야 하는 전투 구조
- Ice, Fire, Lightning, Aura, Gravity, Reflect 계열 마법석
- 웨이브 방어전과 최종 드래곤 전투

### NPC와 상점

- Maid, Merchant, Smith, Steward, Herder, Storehouse Keeper 등 역할 기반 NPC
- Bran, Liz, Lola, Mustafar 등 상점별로 차별화된 판매 품목
- 마을과 도시를 오가며 진행되는 경제/전투/성장 루프

### 데이터 중심 설계

게임 데이터 상당 부분은 텍스트 파일로 분리되어 있어, 아이템·상점·NPC·맵·건물 배치를 코드와 독립적으로 관리할 수 있습니다.

```text
assets/
├── buildings/      # 마을/도시 건물 배치
├── decorations/    # 장식 오브젝트 배치
├── fonts/          # 게임 UI 폰트
├── items/          # 작물, 장비, 재료, 소비 아이템 정의
├── maps/           # 월드/도시/실내 맵
├── npcs/           # NPC 정의 및 배치
├── shops/          # 상점 카탈로그
├── textures/       # 픽셀 아트 텍스처
└── tips/           # 로딩 팁
```

---

## 실행 방법

현재 배포판은 **Windows x64 실행 빌드** 기준입니다.

1. Release 또는 압축 파일을 다운로드합니다.
2. 압축을 해제합니다.
3. `Dragonshire.exe`를 실행합니다.

```text
Dragonshire.exe
assets/
실행방법.txt
```

> `Dragonshire.exe`와 `assets/` 폴더는 반드시 같은 폴더에 있어야 합니다.  
> exe만 따로 옮기면 그래픽, 폰트, 데이터 파일을 찾지 못해 정상 실행되지 않습니다.

### 요구 사항

- Windows 10 이상, 64-bit
- OpenGL 지원 그래픽 환경
- 별도 설치 불필요  
  - SFML 설치 불필요
  - Docker / WSL 불필요
  - Visual C++ 재배포 패키지 별도 설치 불필요

처음 실행 시 Windows SmartScreen 경고가 뜰 수 있습니다. 개인 빌드 실행 파일이라 발생하는 정상적인 경고이며, `추가 정보` → `실행`을 선택하면 됩니다.

---

## 조작법

| 입력 | 동작 |
|---|---|
| `W` `A` `S` `D` | 이동 |
| `E` | 대화, 상점, 건물 진입, 이동 상호작용 |
| 마우스 클릭 | 밭 심기/수확 등 상호작용 |
| `I` | 인벤토리 |
| `B` | 장비 창 |
| `Q` | 장착 무기 전환 |
| `1` ~ `4` | 핫바 소비 아이템 선택 |
| `R` | 근처 동물 먹이 주기 |
| `T` | 마을에서 대량 농장 작업 메뉴 열기 |
| `Esc` | 메뉴 닫기 / 일시정지 |

게임 초반에는 Maid NPC인 **Lilith**의 튜토리얼과 화면 안내를 따라가면 기본 루프를 익힐 수 있습니다.

---

## 게임 루프

```text
작물 재배
   ↓
수확 및 판매 / 가공
   ↓
장비 구매와 건물 업그레이드
   ↓
마을 방어전
   ↓
도시 탐험과 희귀 아이템 확보
   ↓
최종 드래곤 전투
```

Dragonshire는 단순 농장 게임이 아니라, 농장 경제가 곧 전투 준비로 이어지는 구조를 목표로 설계했습니다.  
좋은 작물을 기르고, 생산품을 가공하고, 업그레이드를 통해 마을을 키우는 과정이 결국 더 강한 장비와 전투력으로 연결됩니다.

---

## 콘텐츠 규모

첨부된 배포판 기준으로 다음과 같은 데이터가 포함되어 있습니다.

- 작물 9종
- 씨앗 9종
- 가공품 12종
- 동물 생산품 4종
- 무기 11종
- 방어구 18종
- 마법석 7종
- NPC 정의 20종
- 마을, 도시, 실내 맵
- 200개 이상의 텍스처 파일

---

## 프로젝트 구조

```text
.
├── Dragonshire.exe
├── assets/
│   ├── buildings/
│   ├── decorations/
│   ├── fonts/
│   ├── items/
│   ├── maps/
│   ├── npcs/
│   ├── shops/
│   ├── textures/
│   └── tips/
└── 실행방법.txt
```

---

## 개발 포인트

### 1. 시스템 간 연결성

농사, 생산, 경제, 장비, 전투, 업그레이드가 따로 노는 기능이 아니라 하나의 성장 루프로 이어지도록 구성했습니다. 플레이어가 농장에서 얻은 자원이 전투력으로 이어지고, 전투 보상과 마을 업그레이드가 다시 농장 효율을 높이는 순환 구조를 지향했습니다.

### 2. 확장 가능한 데이터 구조

아이템, 상점, NPC, 건물, 맵 데이터를 외부 텍스트 파일로 분리하여 밸런싱과 콘텐츠 추가가 쉽도록 설계했습니다. 예를 들어 새로운 상점 품목이나 작물, NPC 대사는 코드 수정 없이 데이터 파일 변경만으로 추가할 수 있습니다.

### 3. 플레이 편의성

대량 농장 작업, Storehouse 보관, 핫바 소비 아이템, 날씨 예보, 장비 전환 등 반복 플레이에서 피로도를 줄이는 기능을 포함했습니다.

### 4. 완성도 있는 빌드

Windows 환경에서 별도 설치 없이 바로 실행 가능한 독립 실행 빌드를 제공하여, 평가자와 플레이어가 즉시 게임을 실행할 수 있도록 구성했습니다.

---

## 수상 / 평가

- 서울대학교 프로그래밍 방법론 2026 Spring 팀 프로젝트
- Team 20
- 총 24팀 중 **상위 3팀** 선정
- **Bonus Point** 획득

---

## Credits

### Development

- Team 20 — Dragonshire
- Course: Seoul National University, Programming Methodology, Spring 2026
- Professor: Tae-Seop Moon

### Engine / Library

- SFML — rendering and window/input handling

### Assets

- `tiles.png` includes assets derived from Kenney pixel-art packs:
  - Tiny Town
  - Tiny Dungeon
  - Kenney assets are distributed under Creative Commons CC0 1.0.

### Fonts

Bundled fonts and their licenses are documented in:

```text
assets/fonts/README.md
```

일부 폰트는 재배포 조건이 다를 수 있으므로, 공개 저장소에 올릴 때는 반드시 해당 README와 각 폰트의 라이선스를 확인하세요.

---

## License

이 저장소의 코드와 게임 로직에 대한 라이선스는 아직 명시되지 않았습니다.  
별도 LICENSE 파일이 추가되기 전까지는 모든 권리가 원 제작자에게 있습니다.

Third-party assets, fonts, and libraries are governed by their own licenses.

---

## 한 줄 요약

**Dragonshire는 농사로 성장하고, 마을을 지키고, 결국 드래곤을 잡는 SNU 프로그래밍 방법론 Team 20의 GOAT급 픽셀 RPG 시뮬레이터입니다.**
