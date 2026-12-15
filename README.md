# Guild-Wars-2-ArcDPS-Korean-translation

길드워2 ArcDPS 한글 번역.<br>
AI로 번역하여 오역 및 틀린 번역이 많을 수 있습니다.<br>
잘못 된 부분은 알려주시면 수정하도록 하겠습니다.<br>

## 사용법

- (길드워2 경로)\addons\arcdps 경로에 아래 3개의 파일을 넣으면 됩니다.<br>
  - arcdps_lang.ini<br>
  - arcdps_table_lang_ko.ini<br>
  - arcdps_font.ttf<br>
- 처음 한번만 작업하면 그 뒤로는 자동 업데이트 됩니다.

## 번역 참고

- Boon -> 이로운 효과<br>
- Condition -> 상태 이상 (분과 컨디션은 일관성을 위해 길드워2 한글 패치와 동일하게 번역)<br>
- Dodge -> 닷지<br>
- Defiance bar -> 브레이크바<br>
- CC -> 군중 제어<br>
- Crowd Control -> 군중 제어<br>
- cleanse, strip -> 원문에 Condition에는 cleanse, Boon에는 strip을 사용하는 것 같으며, cleanse는 '제거', strip은 '해제'로 할까 하다가 '제거'로 통일함<br>

## History

- 2026-12-15
  - 'arcdps_lang.ini'에 아래 2라인 추가.
    - 1388="don't load extensions async";
    - 1389="May significantly increase load time";
  - arcdps_table_lang_ko.ini 파일 [ArcDPS Boon Table Github](https://github.com/knoxfighter/GW2-ArcDPS-Boon-Table)에 업로드 되어 있는 영어 버전 파일에 맞춰서 몇 개 항목 삭제 및 라인 맞춤.
  - 릴리즈 업로드 시 버전을 [ArcDPS 공식 사이트](https://www.deltaconnected.com/arcdps/translations/)에 파일 업로드 된 일자로 맞춤.
- 2026-11-08
  - 'polled'를 '폴링'에서 '합산'으로 번역 수정.
- 2026-11-02
  - arcdps_table_lang_ko.ini 파일 수정.
    - Boon_Table.dll 파일 3.2.1 버전 이상의 파일 필요.
- 2026-10-23
  - '해로운 효과'로 번역했던 'Condition'을 길드워2 한글 패치와 일관성 유지를 위해 '상태 이상'으로 변경.
- 2026-10-22
  - 최초 업로드
