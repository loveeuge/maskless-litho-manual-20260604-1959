# MASKLESS LITHO v2.1.6 Manual

PLANCK INC 일반 버전 한글 운용 매뉴얼입니다. 기존 폴더명과 공개 주소는 호환성을 위해 유지합니다.

- 웹 매뉴얼: https://loveeuge.github.io/maskless-litho-manual-20260604-1959/
- 공개 릴리스: https://github.com/loveeuge/maskless-download-site/releases/tag/v2.1.6
- 실행 파일: `maskless_v2_1_6.exe`, `maskless_v2_1_6_fast.exe`
- 본문: `manual_site_v2105/manual_content.py`에서 한·영을 함께 관리합니다.

v2.1.6의 최상위 GDS 설계 자동/미리보기 선택, 한글 경로, Pan View / Move Crop,
커서 기준 휠 확대, Fit View / Go To Crop, 렌즈별 CAD/GDS scale 선택 유지를 설명합니다.
Display Apply, 첫 LED 확인과 30초 확인 제한, Keystone 호환성, LED/current/FAN 정리,
DLP 1920x1080/100%, Focus 일반판 제외와 Fast Portable 안내도 유지합니다.

생성된 `index.html`만 수정하면 다음 생성에서 덮어써집니다. 원본 본문과 생성기를 수정한 뒤 두 언어를 재생성합니다.

```powershell
python -X utf8 manual_site_v2105/build_manual_site.py
python -X utf8 manual_site_v2105_en/build_manual_site_en.py
```

새 메인 창·GDS 이미지는 `*-v2_1_6.png`이며, 바뀌지 않은 화면 설명에는 기존 `*-v2_1_5.png`를 유지합니다.
`IMAGE_REFERENCE.md`에서 구분합니다. 과거 릴리스 변경 기록은 해당 버전 그대로 남깁니다.
캡처는 임시 사용자 데이터와 차단된 USB DLL/명령으로 재현한 UI 예시입니다.
실제 UV 출력·광량·치수 정확도·장비 안전을 검증한 결과가 아닙니다.
대형 GDS의 표시/Frame check/변환 지연은 이번 화면 조작 변경으로 해결됐다고 주장하지 않습니다.

PDF는 `web/download-site/tools/build_manual_pdf.py`로 생성·전체 페이지 렌더 검토 후 각 언어 `downloads/`와
다운로드 사이트에 같은 파일을 복사하고 `downloads/manuals.json`의 실제 페이지 수·byte 수·SHA-256을 갱신합니다.
