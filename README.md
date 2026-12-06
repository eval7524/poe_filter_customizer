# POE 한글 필터 편집기

Path of Exile 아이템 필터(NeverSink 필터)를 한글로 보고 고치는 웹 편집기예요.
FilterBlade에서 받은 필터 위에 내 수정사항을 얹는 방식이라, 새 리그에 새 필터를 받아도 내 설정을 그대로 다시 적용할 수 있어요.

## 쓰는 법

1. FilterBlade에서 받은 `.filter` 파일을 편집기에 끌어다 놓거나 "필터 열기"로 열어요.
2. "필터 보기"에서 카테고리 → 티어별로 아이템을 보고, 칩을 끌어서 티어를 옮기거나 모양·사운드를 바꿔요.
3. 맨 위 검색창에서 아이템을 한글로 찾아 바로 바꿀 수 있어요.
4. "저장 ▾" → 다른 이름으로 저장 / 기존 파일 덮어쓰기.
   - 크롬·엣지: 처음 한 번 `문서/My Games/Path of Exile` 폴더를 고르면 다음부터는 버튼 하나로 바로 저장돼요.
   - 그 밖의 브라우저: `.filter` 파일로 내려받아서 위 폴더에 넣으면 돼요.
5. 게임에서 옵션 → UI → 아이템 필터에서 필터를 고르거나 새로고침해요.

필터 파일, 설정, 올린 사운드는 모두 각자 브라우저에만 저장되고 어디에도 올라가지 않아요.
설정을 옮기거나 나누려면 "내보내기·백업" 탭의 설정 저장(.json)을 쓰세요.

## 파일

- `index.html`: 편집기 전체 (HTML·CSS·JS 한 파일)
- `ko.json`, `ko2.json`: 영어 → 한글 아이템 이름 대응표 (PoE 1 / PoE 2)
- `sample.txt`, `sample2.txt`: 예시 필터 (NeverSink 3-STRICT, PoE 1 / PoE 2)
- `THIRD_PARTY_LICENSES.md`: 함께 들어 있는 서드파티 파일·데이터의 저작권 표시와 라이선스 전문

## 출처와 라이선스

팬이 만든 비공식 도구예요. Grinding Gear Games, FilterBlade, NeverSink와 관계없어요.

- 필터: [NeverSink's Indepth Loot Filter](https://github.com/NeverSinkDev/NeverSink-Filter)와 [NeverSink's filter 2](https://github.com/NeverSinkDev/NeverSink-Filter-for-PoE2), MIT License, Copyright (c) 2026 NeverSink.
  편집기는 필터 원본의 머리말(저작권 표시 포함)을 내보낸 파일에 그대로 남겨요.
- 한글 아이템 이름: [Awakened PoE Trade](https://github.com/SnosMe/awakened-poe-trade)(PoE 1)와 [Exiled Exchange 2](https://github.com/Kvan7/Exiled-Exchange-2)(PoE 2) 데이터, MIT License, Copyright (c) 2020 Alexander Drozdov.
  일부 이름은 [poedb.tw](https://poedb.tw/kr) / [poe2db.tw](https://poe2db.tw/kr)에서 하나씩 확인해 보충했어요.
- 각 라이선스 전문은 [THIRD_PARTY_LICENSES.md](THIRD_PARTY_LICENSES.md)에 있어요.
- Path of Exile, Path of Exile 2와 아이템 이름 등 게임 내용의 권리는 Grinding Gear Games에 있어요.
