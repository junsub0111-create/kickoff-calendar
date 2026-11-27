# 킥오프 캘린더

축구 팬이 앞으로 열리는 경기 일정을 한눈에 보고, 경기별 AI 승부 예측과 볼만한 경기 추천을 받는 모바일 웹 앱입니다.

## 기능 (계획)
- 핵심: 경기 일정 + AI 승부 예측
- 부가 1: 내 팀 즐겨찾기 + 필터
- 부가 2: 순위표 자동 계산
- 부가 3: 선수 검색

현재 상태: 1단계 (빈 틀과 하단 탭 4개)

## 특징
- 순수 HTML/CSS/JavaScript. 빌드 도구와 서버가 없어요.
- `index.html`을 더블클릭해도 동작해요.
- 실행 중에 외부 API를 호출하지 않아요. 설정은 브라우저 localStorage에만 저장해요.

## 폴더 구조
```
index.html
css/style.css
js/app.js
data/        # (2단계 이후) 대회·팀·경기·선수 데이터
tools/       # (2단계 이후) 데이터 수집·모델 학습 스크립트
```

## 실행
`index.html`을 브라우저로 엽니다.

## GitHub Pages 배포 방법
1. GitHub에서 새 저장소를 만들고 이 폴더의 파일을 올립니다 (API 키 파일은 올리지 않아요).
2. 저장소의 **Settings → Pages**로 이동합니다.
3. **Source**를 `Deploy from a branch`로 두고, 브랜치는 `main`, 폴더는 `/ (root)`를 선택한 뒤 Save를 누릅니다.
4. 1~2분 뒤 `https://<사용자이름>.github.io/<저장소이름>/` 주소로 접속할 수 있어요.

모든 경로는 상대 경로를 쓰므로 하위 주소에서도 동작합니다.

## 데이터 출처와 이용 조건
| 데이터 | 출처 | 이용 조건 |
|---|---|---|
| EPL 일정·결과 (지난 시즌 2023-24 ~ 2025-26, 2026-27의 9월 20일까지) | [openfootball/football.json](https://github.com/openfootball/football.json) | CC0-1.0 (공개 도메인, 제한 없음). 저장소 README에서 확인. 2026-27은 원본이 2026-09-22 이후 갱신되지 않아 아래 항목으로 이어받음 |
| EPL 2026-27 일정·결과 (자동 갱신) | [football-data.org](https://www.football-data.org/) v4 무료 키 (GitHub Actions가 하루 2번 수집, 앱은 호출하지 않음) | 무료 플랜: 프리미어리그 포함, 분당 10회, 점수 지연. **재배포·출처 표기 등 이용 조건은 공식 문서에서 찾지 못함 - 사용자가 약관 확인 필요** |
| EPL 선수단·감독 (2026-27, 20팀) | 사용자 제공 명단 파일 (기준일 미상) | `tools/source/epl_2026_27_20.md`(등번호·영문 이름·한글 표기·세부 포지션·감독). 원 출처와 이용 조건은 **확인 필요**. 앱 하단에 "선수단 정보는 참고용이며 실제와 다를 수 있어요"를 표시 |

- 일정 시각은 원본이 영국 현지 시각이라 `tools/fetch_epl.py`가 UTC로 바꿔 저장하고, 화면에서 한국 시간으로 보여줍니다.
- football-data.co.uk(과거 결과 CSV)는 접속과 이용 조건을 확인하지 못해 쓰지 않았습니다.
- 팀 마크(엠블럼)는 `assets/crests/<팀id>.svg|png` 파일이 있는 팀만 보이고, 없는 팀은 대표색 원형 뱃지로 보입니다. 파일을 넣은 뒤 `python -X utf8 -I tools/make_crest_index.py`를 실행하면 반영돼요. 팀 마크는 각 구단의 상표·저작물이므로 **출처와 이용 조건을 아래에 적어야 해요**: (아직 없음)
- 선수 사진은 쓰지 않습니다. 대표색과 한글 팀 이름은 직접 정리한 값입니다.

## 일정·결과 자동 갱신
- `tools/update_results.py`가 football-data.org에서 현재 시즌(2026-27)만 받아 `data/epl/matches.js`를 갱신해요. 팀은 영문 이름(없으면 약칭)으로 `teams.js`의 id와 맞추고, 맞지 않는 팀이 있거나 응답이 이상하면(경기 수가 다르거나 끝난 경기가 줄어듦) 아무것도 쓰지 않고 실패해요. 지난 시즌은 건드리지 않아요.
- 바뀐 경기가 있을 때만 `data/meta.js`의 마지막 갱신 시각도 바뀌고, 앱 하단에 한국 시간으로 보여요.
- `.github/workflows/update-data.yml`이 하루 2번(한국 시간 00:17, 12:17 무렵) 수집 → 모델 학습 → 바뀐 데이터 파일만 커밋해요. 키는 저장소 Secrets `FOOTBALL_DATA_KEY`에서만 읽어요.
- 내 컴퓨터에서: `$env:FOOTBALL_DATA_KEY="키"; python -X utf8 -I tools/update_all.py`
- `tools/fetch_epl.py`(지난 시즌 초기 수집)와 `tools/fetch_players.py`는 더 이상 부르지 않아요. 실행하면 감독 필드나 사용자 제공 선수 명단을 덮어써요.

## 선수단 데이터 만드는 법
- `python -X utf8 -I tools/import_squad_md.py`는 점검 보고만, `--write`를 붙이면 `data/epl/players.js`를 만들고 `data/epl/teams.js`에 `manager`(감독)를 넣어요. 팀이 맞지 않으면 쓰지 않고 목록만 보여줘요.
- 선수 항목: `id, teamId, name(영문), ko(한글), no(등번호), positions(세부 포지션 목록), pos(GK|DF|MF|FW)`. 국적은 명단 파일에 없어서 비어 있어요(화면에서는 숨겨요).
- 예전 football-data.org 수집본은 `tools/source/players_football_data_backup.js`에 보관했어요. 이전 방식(`tools/import_squad_numbers.py`, `data/epl/player_extra.js`)은 더 이상 쓰지 않아요.

## 홈구장
- `data/epl/venues.js`에 팀별 홈구장 이름(한글 + 영문)을 적어 두었어요. 경기 카드와 경기 상세에 홈 팀의 구장으로 보여요.
- 이 값은 외부 데이터에서 받은 것이 아니라 **직접 정리한 값**이에요. 후원사 이름이 바뀌거나 구단이 이전하면 달라질 수 있어서, 공개 전에 각 구단 공식 사이트 등으로 확인해야 해요. (특히 코번트리, 헐 시티, 에버턴, 브렌트퍼드, 브라이턴)

## 선수 검색
- 이름 일부, 팀, 포지션으로 찾아요. 오타나 영문/한글 차이는 2글자 n-gram(Dice 유사도)로 비슷한 이름을 찾고, 결과가 없으면 "혹시 ○○ 선수인가요?"로 제안해요.
- 한글 검색은 한글을 로마자 발음으로 바꿔 영문 이름과 비교하는 근사 방식이라 완벽하지 않아요(예: 살라 → Salah은 되지만, 외데고르 → Ødegaard는 안 돼요).
- 선수 데이터(`data/epl/players.js`)는 사용자 제공 명단 파일(기준일 미상)에서 만든 값이에요. 이적 등이 반영되지 않을 수 있어요.
- 팀별 대표 선수 소개는 `data/epl/featured.js`에 직접 적으면 선수 탭 위쪽에 나와요.

## 순위표 확인 방법
- 앱 순위 탭에서 지난 시즌(예: 2025-26)을 고르면 380경기로 계산한 최종 순위가 나와요. 공식 최종 순위와 비교해 보세요.
- 같은 계산을 글자로 보려면 `python -X utf8 -I tools/check_standings.py [시즌]`을 실행하세요 (득점 합 = 실점 합 같은 내부 검사도 함께 해요).
- 정렬 기준은 승점 → 득실차 → 다득점이에요. 승점이 같고 득실차·득점까지 같으면 이름순으로 두므로, 실제로는 그 이후 기준(상대 전적 등)으로 갈릴 수 있어요.

## 데이터 다시 만들기 (개발용)
팀·경기만 한 번에 갱신 (인터넷 필요, 키 불필요):
```
python -I tools/update_all.py
```
선수 명단까지 함께 갱신 (PowerShell, 무료 키 필요. 키는 환경변수로만 넣어요):
```
$env:FOOTBALL_DATA_KEY = "발급받은키"; python -I tools/update_all.py --players
```
개별 실행: `python -I tools/fetch_epl.py`, `python -I tools/fetch_players.py`
API 키는 파일이나 GitHub에 남기지 않습니다. `tools/`는 개발용이며 앱 실행에는 쓰이지 않습니다.
