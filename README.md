# 🎮 Core Keeper 모작 — MFC 맵 툴 팀 프로젝트

> Core Keeper를 모작한 2인 팀 프로젝트입니다. MFC로 맵 · 플레이어 · 동물 툴을 만들고, 툴에서 저장한 데이터를 DirectX 9 클라이언트에서 불러와 실행합니다.
> 팀장을 맡았고, **맵 툴 전체와 클라이언트의 맵 불러오기 · 출력**을 담당했습니다.

<!-- 📷 대표 이미지: 맵 툴 전체 화면 (왼쪽 타일 팔레트 + 가운데 맵 + 미니맵) 스크린샷 또는 GIF → docs/main.gif -->

▶️ **[시연 영상 (YouTube)](https://youtu.be/Ejw2vaCh76g)**

<br>

## 📌 프로젝트 개요

| 항목 | 내용 |
|---|---|
| 기간 | 2025.01.24 ~ 2025.02.07 (약 2주) |
| 인원 | 2명 (맵 툴 1, 플레이어 · 동물 툴 1) |
| 담당 | **팀장, 맵 툴, 클라이언트 맵 불러오기 · 출력** |
| 언어 · 라이브러리 | C++, MFC, DirectX 9 |
| 개발 환경 | Visual Studio 2022, GitHub (브랜치 + Pull Request) |

<br>

## 🙋 담당 업무 요약

| 분류 | 내용 |
|---|---|
| **타일 편집** | 마우스 피킹으로 타일 선택, 바닥 · 벽 · 광석 · 장식 4개 레이어를 한 타일에 겹쳐 배치 |
| **오토 타일링** | 주변 3×3 벽 배치를 9비트 마스크로 만들어 벽 모양 이미지를 자동 선택 |
| **편집 편의** | 확대 · 축소, 스크롤, 그리드 표시, 미니맵(Mini View) |
| **맵 오브젝트** | 가구 · 장식 등 맵 오브젝트를 타일 위에 설치하는 별도 툴 |
| **저장 / 불러오기** | 타일과 맵 오브젝트를 구조체 단위 바이너리 파일로 저장, 툴과 클라이언트가 같은 구조체로 읽음 |
| **클라이언트** | 툴에서 저장한 맵 데이터를 읽어 지형과 오브젝트를 출력 |

<br>

## 🏗️ 프로젝트 구조

```
MFC_Tool-Teamproject/TeamProject
├─ Header/   툴과 클라이언트가 함께 쓰는 구조체 · 열거형 · 매크로 (Struct.h, Enum.h, Define.h)
├─ Tool/     MFC 툴 (맵 툴, 맵 오브젝트 툴, 플레이어 툴, 동물 툴)
├─ Client/   DirectX 9 클라이언트 (툴 데이터를 불러와 실행)
├─ Data/     툴에서 저장한 .dat 파일
└─ Texture/  타일 · 오브젝트 · 캐릭터 이미지
```

툴과 클라이언트가 `Header/`의 구조체를 함께 씁니다. 그래서 툴에서 `WriteFile`로 쓴 구조체를 클라이언트가 같은 크기 그대로 `ReadFile`로 읽을 수 있습니다.

<br>

## ✨ 주요 구현

### 1. 레이어로 겹치는 타일 구조

<!-- 📷 이미지: 같은 칸에 바닥 + 벽 + 광석이 겹쳐 있는 모습, 또는 레이어(라디오 버튼)를 바꿔 가며 칠하는 GIF → docs/tile_layers.gif -->

Core Keeper의 맵은 한 칸에 바닥 위로 벽이나 광석, 장식이 함께 올라갑니다. 그래서 타일 하나가 레이어마다 정보를 따로 갖도록 만들었습니다.

```cpp
typedef struct tagTileObject
{
    bool         bExist;
    BYTE         byDrawID;       // 몇 번 타일 이미지인지
    TILETERRAIN  eTileTerrain;   // 지형 (흙, 모래, 돌, 물 ...)
}TILEOBJ;

typedef struct tagTile
{
    D3DXVECTOR3  vPos;           // 타일의 중점 좌표
    D3DXVECTOR2  vSize;
    BYTE         byOption;       // 충돌 여부
    TILEOBJ      tObject[OPT_END];   // OPT_GROUND, OPT_WALL, OPT_ORE, OPT_DECO
    ...
}TILE;
```

- 벽과 광석을 놓으면 그 타일은 충돌 타일이 되고, 바닥과 장식만 있으면 지나갈 수 있습니다.
- 광석은 벽 안에 박혀 있는 형태라서, **벽이 없는 칸에는 광석을 놓을 수 없게** 예외 처리했습니다.

📂 [`Struct.h`](TeamProject/Header/Struct.h) · [`CTerrain.cpp`](TeamProject/Tool/CTerrain.cpp)

### 2. 3×3 비트마스크 오토 타일링

<!-- 📷 이미지: 벽을 한 칸씩 칠할 때 주변 벽 모양이 자동으로 바뀌는 GIF → docs/autotile.gif (가장 추천하는 GIF) -->
<!-- 📷 이미지(선택): 3×3 칸과 9비트 값의 대응을 그린 간단한 그림 → docs/autotile_bitmask.png -->

**문제**: 벽은 이웃한 벽이 어느 방향에 있느냐에 따라 모서리 · 끝 · 가운데 등 그려야 할 이미지가 달라집니다. 이걸 사용자가 하나하나 골라 칠하면 맵을 만들기가 매우 번거롭습니다.

**해결**: 벽을 놓거나 지울 때마다 주변 3×3 칸의 벽 유무를 **9비트 정수 하나**로 만들고, 비트 패턴으로 이미지 번호를 고릅니다.

```cpp
// 3×3 칸을 왼쪽 위부터 오른쪽 아래까지 비트 하나씩     예) 0 1 0
// (LUP, UP, RUP, L, CENTER, R, LDOWN, DOWN, RDOWN)         0 1 1  →  0b010011010
int iRes = 0b000000000;                                  //  0 1 0
for (int i = 0; i < 9; ++i)
{
    int Idx = iIndex + TILEX * ((i / 3) - 1) + ((i % 3) - 1);
    if (m_vecTile[Idx]->tObject[OPT_WALL].bExist)
        iRes |= 1 << (8 - i);
}

if ((iRes & 0b010101010) == 0b010101010) {   // 상하좌우가 모두 벽
    drawID = ((iRes & 0b101000101) == 0) ? 16 : 7;
}
...
else if ((iRes & 0b010011010) == 0b010011010) drawID = 6;   // 위 · 오른쪽 · 아래가 벽
```

- 벽 하나가 바뀌면 그 칸만이 아니라 **주변 8칸도 다시 검사**합니다. 이웃 벽의 모양도 함께 바뀌어야 하기 때문입니다.
- 이미지가 여러 장 있는 직선 구간은 `rand()`로 골라, 긴 벽이 똑같은 무늬로 반복되지 않게 했습니다.

📂 [`CTerrain.cpp` — `Tile_Change()`, `Check_TileHead()`](TeamProject/Tool/CTerrain.cpp)

### 3. 편집 화면 — 확대 · 축소와 미니맵

<!-- 📷 이미지: 확대 · 축소하는 GIF와 오른쪽 미니맵 스크린샷 → docs/zoom.gif, docs/minimap.jpg -->

- 40×40 타일 맵을 편하게 편집할 수 있도록 확대 · 축소와 스크롤을 넣었습니다. 확대 배율을 월드 행렬의 스케일에 곱해 그리고, 마우스 좌표는 같은 배율로 나눠 피킹 위치를 맞춥니다.
- 별도 창(`CMiniView`)에 맵 전체를 작게 그려, 지금 어디를 편집하는지 한눈에 볼 수 있게 했습니다.

📂 [`ToolView.cpp`](TeamProject/Tool/ToolView.cpp) · [`CMiniView.cpp`](TeamProject/Tool/CMiniView.cpp)

### 4. 맵 오브젝트 툴

<!-- 📷 이미지: 맵 오브젝트 툴 대화상자와 맵 위에 가구를 놓는 모습 → docs/mapobj_tool.jpg -->

- 상자, 작업대, 가구 같은 오브젝트를 종류(기능성 가구 · 생활 가구 · 장식)별 목록에서 골라 타일 위에 설치합니다.
- 오브젝트는 설치된 타일 인덱스를 함께 저장해, 클라이언트에서도 같은 자리에 놓입니다.

📂 [`CMapObjTool.cpp`](TeamProject/Tool/CMapObjTool.cpp) · [`CMapObject.cpp`](TeamProject/Client/CMapObject.cpp)

### 5. 바이너리 저장 · 불러오기와 클라이언트 연동

<!-- 📷 이미지: 툴에서 만든 맵과 클라이언트 실행 화면을 나란히 → docs/tool_vs_client.jpg -->

- 타일은 `TILE` 구조체, 오브젝트는 `MAPOBJ` 구조체 단위로 `WriteFile` 해 `.dat` 파일로 저장합니다.
- 클라이언트도 같은 `Header/Struct.h`를 쓰기 때문에, 구조체 크기만큼 `ReadFile`로 읽어 그대로 지형과 오브젝트를 만듭니다.

📂 [`CMapTool.cpp` — `OnClickedSave()`, `OnBnClickedLoad()`](TeamProject/Tool/CMapTool.cpp) · [`MyTerrain.cpp`](TeamProject/Client/MyTerrain.cpp)

<br>

## 👥 팀원

| 이름 | 담당 | GitHub |
|---|---|---|
| **박채영** | 팀장, 맵 툴, 맵 오브젝트 툴, 클라이언트 맵 연동 | [@Centimeter-AP](https://github.com/Centimeter-AP) |
| | 플레이어 툴, 동물 툴 | [@YUgyeong-Choi](https://github.com/YUgyeong-Choi) |

<br>

> 이 프로젝트는 학습 목적의 모작이며, 원작 Core Keeper의 모든 권리는 원작사에 있습니다.

> 이 README의 정리에는 AI(Claude)의 도움을 받았으며, 담당한 코드는 직접 작성했습니다.

📧 bcy4601@gmail.com
