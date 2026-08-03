# 명성교회 말씀 도우미 (프로토타입)

김하나 담임목사님의 유튜브 설교 자막을 근거로 질문에 답을 찾아주는 대화형 웹 프로토타입입니다.
GitHub Pages로 배포됩니다 → **https://stmsis-png.github.io/sermon-helper/**

## 파일 구조

| 파일 | 설명 |
|---|---|
| `index.html` | **배포되는 완성본.** GitHub Pages가 이 파일을 서비스합니다. (아래 재료로 생성됨) |
| `app_template.html` | UI 템플릿 + 기독교적 세계관 시리즈(WV) 데이터. `__DATA__`/`__QA__` 자리표시자를 build.py가 채웁니다. |
| `parse.py` | 설교 메타데이터·1장 요약 원고를 담고, 자막(raw_*.txt)을 타임스탬프 chunk로 파싱해 `sermons.json` 생성 |
| `build.py` | `app_template.html`에 `sermons.json`과 예시 Q&A를 주입해 최종 `index.html` 생성 |
| `sermons.json` | parse.py가 생성하는 설교 데이터(검색·아카이브·요약용). 직접 수정하지 말 것 |
| `raw_1_20260712.txt` 등 | 유튜브 자막 원문("N분 M초" 마커 포함). 정밀 검색 타임스탬프가 필요한 설교만 보관 |

## 다시 빌드하는 법

```bash
python3 parse.py   # raw_*.txt + parse.py 데이터 → sermons.json
python3 build.py   # app_template.html + sermons.json → index.html
```

그 후 `index.html`을 이 저장소에 덮어쓰기(커밋)하면 1~2분 내 사이트에 반영됩니다.

## 설교를 추가하려면

1. 유튜브에서 설교 자막을 확보한다.
2. 정밀 타임스탬프가 필요하면 `raw_날짜.txt`로 저장하고 `parse.py`의 `SERMONS`에 `file` 항목으로 추가.
   간단히 추가하려면 `file` 없이 `outline`에 `t`(초) 값을 넣으면 outline이 검색 chunk로 쓰인다.
3. 각 설교에는 date·title·scripture·topics·summary·core·outline·illustrations·application 필드를 채운다.
4. 기독교적 세계관 시리즈는 `app_template.html`의 `WV` 배열에서 관리한다.
5. `python3 parse.py && python3 build.py` 실행 후 `index.html` 커밋.

## 답변 원칙 (신앙적 안전장치)

- 설교에 근거가 있는 내용만 답하고, 없으면 "목사님께 직접 여쭤보시길 권합니다"로 안내
- 모든 답변에 출처(설교 제목·날짜·영상 시점) 표시
- 교리 논쟁·타 교단 비판·정치 주제에는 답하지 않음
- 심방·상담 필요 사안은 교역자 연결 안내
- 공개 전 목사님·당회 검토

> 설교 텍스트는 유튜브 자동 자막에서 추출되어 오탈자가 있을 수 있으며, 정식 구축 시 검수를 거칩니다.
