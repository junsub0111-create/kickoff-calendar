# 진행 상황 (새 대화를 시작할 때 이 파일부터 읽기)

마지막 갱신: 2026-11-27

## 단계별 상태
| 단계 | 내용 | 상태 |
|---|---|---|
| 1 | 빈 틀, 하단 탭 4개 | 완료 |
| 2 | 데이터 구조, EPL 데이터(팀 27, 경기 1520, 선수 546) | 완료 |
| 3 | 일정 화면 (대회 칩, 날짜 스트립, 결과 미반영, 데이터 기준일) | 완료 |
| 4 | 예측 모델(포아송 공격/수비 + 홈 어드밴티지), `js/predict.js` | 완료 (검증: 정확도 42.0%, 로그손실 1.0719, 항상 홈승 37.6%) |
| 5 | 확률 막대, 경기 상세 시트, 이번 주 볼만한 경기 | 완료 |
| 6 | 내 팀 즐겨찾기(localStorage), 내 팀만 보기 | 완료 |
| 7 | 순위표 (최근 5경기, 지난 시즌 선택) | 완료. 공식 순위와의 비교는 사용자가 확인 필요 |
| 8 | 선수 검색 (이름 일부, 팀·포지션, n-gram, 한글 검색) | 완료 |
| 추가 | 팀 마크(`assets/crests/`), 홈구장(`data/epl/venues.js`), 등번호·한글 이름(`data/epl/player_extra.js`) | 마크 20팀 완료, 구장은 직접 정리한 값(확인 필요), 등번호는 리버풀만 |
| 추가2 | 선수단 교체 (2026-11-27): `tools/source/epl_2026_27_20.md` → `tools/import_squad_md.py --write` → `data/epl/players.js`(20팀 566명, 세부 포지션·한글 이름·등번호), `teams.js`에 `manager`. 앱 하단 "참고용" 문구, README 출처 "사용자 제공 명단 파일(기준일 미상)". 옛 football-data 수집본은 `tools/source/players_football_data_backup.js`. `player_extra.js`·`import_squad_numbers.py`는 더 이상 안 씀 | 완료. 확인 필요: 에버턴 22명, 헐 시티 21번 LM 표기, 명단 원 출처·이용 조건 |
| 추가3 | 일정 자동 갱신 (2026-11-27): openfootball은 2026-09-22 이후 멈춤(6~11라운드 60경기 결과 없음) → 현재 시즌만 football-data.org로 갱신. `tools/update_results.py`(팀 이름 매칭, 이상 응답이면 중단), `tools/update_all.py` 정리, `.github/workflows/update-data.yml`(하루 2번), `data/meta.js` + 앱 하단 "데이터 마지막 갱신" | 코드 완료, 가짜 응답으로 로컬 검증. **실제 API 호출은 아직 못 해 봄**(키 필요) → GitHub Secrets 설정 후 Actions에서 Run workflow로 확인. football-data.org 이용 조건 확인 필요 |
| 9 | 모바일 점검, 빈 화면 점검, 외부 호출 최종 점검 | 완료 (2026-11-27): 360/430px 가로 넘침 없음(날짜·칩 줄은 의도된 가로 스크롤), 탭 4개 모두 안내 문구 있음, 외부 호출·API 키 없음, 콘솔 경고 없음. 남은 예외: 팀 뱃지 약칭 글자 9~11px(원 안에 들어가야 해서) |
| 9-배포 | **GitHub Pages 배포** | **사용자 작업 필요**: GitHub 저장소 만들고 올린 뒤 Settings > Pages (README 배포 절차 참고). 접속 주소 확보 전 |
| 10~13 | 라리가/세리에A, 챔스/유로파, A매치, 최종 배포 | 아직 안 함 |

## 아직 남은 일 (우선순위)
1. 9단계 배포: 접속 주소 확보 (점검은 끝남)
2. 화면 상단 설명 문구를 "누가" 들어가는 한 문장으로 바꾸기 (예: "축구 팬이 …")
3. 나머지 19팀 등번호·한글 이름 (사용자가 CSV로 제공 → `inputs/`에 넣고 `tools/import_squad_numbers.py`)
4. 팀별 대표 선수 한 명 소개 (`data/epl/featured.js`): 기준을 사용자가 정해야 함. 선수 이름을 임의로 만들지 않기
5. 예상 라인업: 데이터 없음. 사용자가 파일을 제공하거나(FPL 공개 데이터 등) 선발 횟수 기반 추정으로 진행. 확정 정보처럼 보이지 않게 "추정" 표기
6. README의 데이터 출처·이용 조건 확인 (football-data.org, openfootball, 팀 마크, 등번호 표, FPL 사용 시)
7. 순위표를 공식 2025-26 최종 순위와 비교

## 자주 쓰는 명령 (프로젝트 폴더에서)
```
python -I tools/update_all.py                       # 팀·경기 갱신 (키 불필요)
$env:FOOTBALL_DATA_KEY="새키"; python -I tools/update_all.py --players   # 선수까지 (키는 파일에 저장 금지)
python -I tools/train_model.py                      # 예측 모델 다시 학습
python -X utf8 -I tools/make_crest_index.py         # assets/crests/ 마크 목록 갱신
python -X utf8 -I tools/import_squad_numbers.py     # inputs/squad_numbers.csv → 등번호·한글 이름
python -X utf8 -I tools/check_standings.py [시즌]   # 순위 계산 확인
```
- 앱 보기: `index.html`을 Edge로 직접 열기 (미리보기 창은 옆 파일을 못 읽음). 수정 후 Ctrl+F5.
- 데이터 갱신 뒤에는 모델 재학습과 등번호 맞추기를 다시 실행.

## 지켜야 할 것 (CLAUDE.md 요약)
- 완성품은 실행 중 외부/AI API 호출 금지. fetch·XMLHttpRequest·WebSocket·http 주소 없음 (tools/ 제외)
- 개인정보 금지(사진, 생년월일, 연락처). API 키는 파일에 저장 금지
- 데이터가 없으면 지어내지 말고 사용자에게 알리기
- 한 단계씩 진행하고, 끝날 때 3줄 이내 요약
