# 내전 MMR 밸런서

롤(LoL) 내전 친구 약 20명용 팀 밸런싱 도구. 승패만으로 Elo 기반 MMR을 갱신하고, 참가자를 평균 MMR 차이가 가장 작게 두 팀으로 나눈다.

## 현재 상태
- 단일 파일 `index.html` (HTML + CSS + vanilla JS, 빌드 없음, 외부 라이브러리 없음). GitHub Pages가 저장소 파일을 그대로 공개하므로 앱 사본(옛 버전 html 등)을 저장소에 두지 않는다(같은 Firestore에 옛 로직으로 쓸 수 있음)
- Claude 아티팩트로 배포: https://claude.ai/artifact/HpJkteQe4aXS2sTck9qZKi (capabilities `db`). 공유 저장은 아티팩트 `db` 런타임에 의존
- 저장소 우선순위: `FIREBASE_CONFIG`가 있으면 Firestore(로그인 없이 공유, GitHub Pages 배포용) → 아티팩트 `db` → `localStorage`(이 기기에만 저장)
- Firestore compat SDK(gstatic 10.12.2)는 `repo`가 쓰는 API와 같은 모양이라 `this.db`에 그대로 넣는다. 보안 규칙은 `firestore.rules`(players, matches, series, trash 공개 읽기/쓰기)
- UI 언어는 한국어. 폰트는 Google Fonts(Noto Sans KR, Chakra Petch)
- 아티팩트로 다시 올릴 때는 `<body>` 안쪽(`<title>`부터 `</script>`까지)만 게시한다. 저장소 파일의 doctype/head 래퍼는 단독 실행용

## 작업 규칙
- 배포: 변경을 확인한 뒤 작업 브랜치와 `main`에 바로 push(사용자 상시 허락, 진행 중 시리즈가 있어도 따로 묻지 않음)
- 먼저 `index.html`의 기존 패턴(저장소 래퍼 `repo`, `render*` 함수, CSS 토큰)을 읽고 따른다
- 수정은 최소 범위로. 구조 개편이나 프레임워크 도입은 요청 시에만
- 색은 `:root` 토큰만 사용(하드코딩 금지). 테마는 픽창 분위기 하나(항상 어두운 남색 + 금색, `color-scheme: dark` + `<meta name="color-scheme" content="dark">`(폰 브라우저 강제 다크 모드 방지), 라이트 모드 없음. 금색 글씨는 `background-clip: text` 대신 단색 + 빛 효과). 사이트 전체 덮어쓰기는 `</style>` 직전 `픽창 테마` 구간
- 코드, 기술 용어는 영어, 화면 문구는 한국어
- 변경 후 확인: 스크립트 구문(`node --check`), 순수 로직 샘플 실행, 폰 폭(약 400px)에서 가로 스크롤 없음

## 데이터 모델 (db 컬렉션)
- `players/{id}`: `name`, `mmr`(정수), `pos`(선호 포지션 키 배열, 최대 2개, 0번이 주 포지션. 없거나 빈 배열 = 상관없음), `games`, `wins`, `losses`(세트 기준), `sWins`, `sLosses`(시리즈 기준, 시리즈가 끝나는 세트에서만 갱신), `setStreak`(세트 기준 연속, 매 세트 갱신, 가속에 사용), `avoid`(기피 포지션 키 1개 또는 빈 문자열, 편집 패널 `#editAvoid`. 선호와 겹치면 안 됨. 점수 계산에는 안 씀), `riotNames[]`(결과창 닉네임 자동 연결용), `icon`(프로필 사진: Data Dragon 챔피언 id 또는 소환사 아이콘 `pi:{id}`(입력칸 값 `아이콘 {id}`, `#iconSearch` → CommunityDragon ko_kr `summoner-icons.json` 제목 검색 `iconList`, 그림은 ddragon `profileicon`), 편집 패널 `#editIcon` 한국어 이름 datalist `champList` → `champId`(챔피언 목록을 못 받았으면 저장된 값 그대로만 통과). `face(p)`가 칩 `.cav`·팀 카드 `.av`·드래프트 `.dav`에 초상화, 없으면 이름 첫 글자. 버전은 `lolNames` 캐시 `ver`, 전역 `DD`), `aliases[]`(AKA, 카톡 붙여넣기 선택용), `lates`(지각 횟수), `lateLog[]`(지각마다 깎은 점수), `mmrLog[{type,from,to,ts}]`(경기 밖 MMR 변경: `manual` 선수 편집·`late` 지각·`lateUndo` 지각 취소, `mmrLogAdd`. 경기 증감은 matches.deltas. 편집 패널 `#editMmrLog`(`renderMmrLog`)가 둘을 시간순으로 합쳐 최근 10개), `streak`(시리즈 기준 연승 양수/연패 음수, 시리즈가 끝나는 세트에서만 `nextStreak`로 갱신. `시리즈 종료`로 중단하면 변화 없음), `ts`
- `matches/{id}`: `ts`, `blue[]`, `red[]`(선수 id), `names{id:이름}`, `roles{id:포지션}`(배정 포지션, 이전 기록엔 없음), `series`(시리즈 id), `game`(세트 번호), `deltas{id:증감}`, `winner`('blue'|'red'), `pBlue`(블루 예상 승률 %), `prevStreak{id:n}`(시리즈를 끝낸 세트에만. 취소 시 되돌릴 이전 연속 값), `prevSetStreak{id:n}`(매 세트. 최근 경기 삭제 시 되돌릴 이전 세트 연속 값), `stats{id:{team,name,champion,level,kills,deaths,assists,cs,gold,damage,items[],extra[{key,value}]}}`, `statsMeta{duration,winner,teams,notes,ts}`(결과창 인식 결과), `mode`·`edited`(기록 당시 시리즈 값. 자동 팀 짜기 평가용, 기록 카드에 `자동`/`드래프트`·`수정` 표시)
- `series/current`: 진행 중 시리즈 공유 문서. `active`, `sid`, `blue[]`, `red[]`, `roles`, `key`, `score{blue,red}`, `done`, `winner`, `mode`('auto' 자동 | 'draft' 드래프트 | '' 예전), `edited`(팀 교환·교체·리플레이 맞추기로 구성이 바뀜, `exchange`가 설정. 포지션만 교환은 아님), `ts`. 시리즈가 끝나면 `done:true`로 결과를 남기고(같은 팀으로 한 번 더 / 결과 닫기), 닫으면 `{active:false}`
- 3판 2선 / 5판 3선: 시리즈 문서 `wins`(2|3, 없으면 `SERIES_WINS`=2, `winsOf`). 1세트 전에만 시리즈 라벨 버튼 `#btnBo`로 전환, 기기별 `localStorage` `mmr-bo`가 새 시리즈 기본값(`nextWins`), `같은 팀으로 한 번 더`는 이전 값 유지. 경기 문서에도 `wins` 기록(삭제로 시리즈 복원 시 사용). 한 번 짠 팀으로 한쪽이 `wins`승할 때까지 유지. MMR은 세트마다 갱신. 시리즈 중에는 다시 짜기 불가, `시리즈 종료`로 중단. 참가자는 `#subOut`/`#subIn`/`#btnSub`(`subPlayer`)로 한 명씩 교체: 점수 유지, 들어온 선수가 팀·포지션 승계, 참가자 선택도 맞춤. 시리즈 전적은 끝나는 세트의 선수만
- 기록/취소는 `repo.recordGame`/`repo.undoGame`. Firebase는 transaction + `FieldValue.increment`로 처리하고 경기 id는 `{sid}-g{세트}`(진행 중 시리즈의 이전 세트를 지워 같은 번호가 이미 있으면 `-{시각36진}`을 붙임). 중복 기록은 transaction 안의 `sameSeries` 검사가 막는다(code `stale`). 아티팩트 db/local은 순차 쓰기
- 방장: `series.host`(선수 id). 시리즈를 만든 사람(팀 짜기·드래프트 시작·한 번 더). `updateSeries`(takeover 인자)·`recordGame`·현재 시리즈 경기 `trashGame`은 방장 아니면 code `host`로 거부. 방장 없는 예전 시리즈는 처음 수정한 사람이 방장. 끝난 시리즈(`done`)는 방장이 아니어도 닫기·한 번 더·새로 짜기 가능. `recordGame`은 transaction 안의 최신 `host`로도 검사. 시리즈 화면 위 `.hostbar`에 방장 이름, 남은 보기 전용(버튼 disabled), `방장 넘겨받기`(`#btnTakeHost`, 2단계)
- 동시 사용 안전장치: `recordGame(s, winner, names, map, extra, bonus)`는 증감을 직접 계산(Firebase는 transaction 안에서 읽은 최신 선수 값으로)하고, 서버 시리즈가 화면의 `s`와 다르면(`sameSeries`: sid·점수·done·wins·팀·포지션) `stale`로 멈춘다. 시리즈 변경은 모두 `repo.updateSeries(s, mutate)`(같은 검사 후 수정), 팀 교환·교체·리플레이 팀 맞추기는 공용 `exchange(c, {id: 바꿀 id})`. 선수 점수 변경은 `repo.patchPlayer(id, fn)`(최신 값 기준, 지각·지각 취소), 펜타는 `repo.applyPenta`(경기·선수 한 transaction). 선수 편집 저장도 `patchPlayer`(MMR 칸을 연 뒤 바꿨을 때만(`state.editMmr0`) MMR을 쓰고 최신 값 기준으로 `mmrLog` 추가. 안 바꿨으면 MMR은 건드리지 않아 편집 중 기록된 경기 점수를 덮어쓰지 않음)
- 같은 팀/다른 팀 조건: 기기별 `localStorage` `mmr-cons` `{same:[[id..]], diff:[[a,b]]}`. 같은 팀 묶음 최대 5명(겹치면 합침), 다른 팀은 2명 쌍. `pickSplit`의 `fitsCons`로 조합을 거른 뒤 기존 규칙 적용. 만족하는 조합이 없으면 null
- 삭제는 `repo.trashGame`: 아무 경기나 선택 가능. `deltas`·전적·시리즈 전적을 역으로 적용하고 경기를 `trash/{id}`(원본 + `deletedAt`)로 옮긴다. 가장 최근 경기일 때만 연승(`prevStreak`, `prevSetStreak`)과 진행 중 시리즈를 되돌린다(단, 다른 시리즈가 끝나지 않은 상태면 0:0이어도 그대로 둔다). 이전 경기는 그 경기 증감만 빼므로 이후 경기의 증감은 재계산하지 않는다
- 휴지통: 기록 탭 아래. `repo.restoreGame`(증감·전적 재적용, 연승·시리즈는 그대로. 같은 id 경기가 이미 있으면 `-r{시각}` 새 id로 복원해 덮어쓰지 않음) / `repo.purgeTrash`(완전 삭제, 2단계 확인)
- `localStorage` 모드: 키 `mmr-balancer-v1`에 `{players:{}, matches:{}}`. 참가자 선택은 `mmr-sel`(삭제된 선수 정리는 선수 목록을 받은 뒤에만. 선택 인원은 목록에 있는 선수만 세서 로딩 중에는 팀 짜기 버튼이 꺼짐)

## 결과창 인식
- `worker/scoreboard.js`: Cloudflare Worker. POST `{image(base64), mime}` → Gemini `generateContent`(responseSchema, 기본 `gemini-3.8-flash`, env `GEMINI_MODEL`) → `{result}`. 키는 Worker Secret `GEMINI_API_KEY`. Origin은 `ALLOWED_ORIGINS`만 허용
- `worker/apps-script.gs`: 같은 기능의 Google Apps Script 웹 앱. **현재 사용 중**(`VISION_URL`). Cloudflare에서 Gemini가 `User location is not supported`를 낼 때 사용(Google 서버라 지역 제한 없음). 키는 스크립트 속성 `GEMINI_API_KEY`. Origin 검사 불가. PROMPT/SCHEMA는 scoreboard.js와 같게 유지
- 사이트: 요청은 `text/plain`(preflight 없음)으로 보내 두 중계 모두 호환. `VISION_URL`이 있으면 기록 카드에 결과창 올리기 버튼. 이미지는 긴 변 2000px JPEG로 줄여 보냄 → `autoMap`(riotNames, 이름 일치/포함. 대소문자·공백·#태그 무시, l/I/1/|/i와 O/0/o는 같은 글자로 비교)으로 선수 연결 → 사용자가 확인 후 `repo.updateMatch`로 저장(이미 stats가 있으면 `mergeStat`으로 합침: 새로 읽힌 값만 덮고 null·빈 값은 기존 유지, extra는 key 기준 합침. 점수판 탭 + 통계 탭처럼 여러 장 올리기용), 연결한 닉네임은 `riotNames`에 추가. 파일 선택을 취소하면 `state.upload`에 `{mid}`만 남으므로 패널은 읽는 중·오류·결과가 있을 때만 연다(`upOpen`)

## 리플레이(.rofl) 업로드
- 기록 카드의 `리플레이 올리기`: 파일 끝 2MB만 읽어 `parseReplayText`로 `{"gameLength","statsJson"}`를 찾고(ROFL2 확인, 2026-11 기준) 결과창과 같은 모양으로 변환. AI·서버 없음
- 챔피언(`SKIN`)·아이템 ID는 Data Dragon ko_KR(`lolNames`, `localStorage` `mmr-ddragon` 하루 캐시, 새로 못 받으면 지난 캐시)로 한국어 이름 변환. 캐시도 없으면 원문
- 이름은 `RIOT_ID_GAME_NAME#RIOT_ID_TAG_LINE`, CS는 미니언+정글, 딜량은 `TOTAL_DAMAGE_DEALT_TO_CHAMPIONS`, `extra`에 받은 피해·시야·와드·멀티킬 등. 팀 100=blue, 200=red(게임 내 진영)
- 이후 선수 연결·저장·합치기는 결과창 업로드와 같음
- 팀 짜기의 `리플레이로 기록`(다시 짜기/시리즈 종료 오른쪽, 블루·레드 승리 버튼은 그 아래 줄): 진행 중 시리즈에 리플레이 여러 개를 한 번에. 파일 이름의 경기 번호(`replayGameId`, 클수록 나중)로 세트 순서를 정하고, `autoMap`으로 연결된 선수의 게임 내 진영 다수결(`replayWinner`)로 시리즈 기준 승리 팀을 판정 → 미리보기 → `recordGame` + `updateMatch(stats)` 순서대로. 시리즈가 끝나면 남은 파일은 버림. `statsMeta.gameId`로 이미 기록된 리플레이는 제외. 닉네임 연결이 0명이면 기록 불가. 리플레이에서 앱과 반대 팀에서 뛴 선수(`replayWinner`의 `wrong`, 진영 다수결의 소수 쪽)가 있으면 이름을 보여 주고 기록을 막음. 블루·레드 쪽 인원이 같으면 `리플레이대로 팀 맞추기`(`fixReplayTeams`, `replayFixPlan`: 리플레이 포지션이 같은 상대와 짝지어 자리 승계, 바뀔 내용 표시 + 2단계 확인, 세트 진행 중에도 허용)로 고친 뒤 기록
- 끝난 시리즈 화면의 `리플레이로 통계 추가`(attach 모드): 승패·MMR은 건드리지 않고 `mergeStat`으로 합쳐 붙임. 같은 경기 번호가 이미 붙은 세트가 있으면 그 세트로(빠진 선수 보충용 재업로드 허용), 아니면 아직 리플레이가 없는 세트에 경기 번호순. 리플레이 승패가 기록과 다르면 `기록과 다름` 경고. 기본은 순서대로 배정하되 미리보기에서 세트를 직접 고를 수 있고, 같은 세트를 두 번 고르면 막음
- 리플레이 일괄 처리 공통: 같은 선택 안의 같은 경기 번호도 제외, 이름 바뀐 파일(번호 없음)은 맨 뒤(`byGameId`). 통계는 `recordGame(..., extra)`로 경기 문서에 함께 써서 gameId 누락을 막음. 저장 반영 대기(`waitFor`)가 8초를 넘으면 멈추고 알림. 시리즈가 바뀌면(sid·done) 열려 있던 미리보기는 버림. 통계 저장은 `statsPatch` + `learnRiotNames` 공용(빈 값은 기존 유지). 자동 연결 안 된 닉네임은 미리보기 `닉네임이 연결되지 않은 플레이어`에서 직접 선수를 고르면(`plan.extra`, `applyExtraMap`) 모든 파일에 적용되고 승패도 다시 판정. 미리보기는 그릴 때마다 지금 팀으로 다시 판정(`applyExtraMap`, 미리보기를 연 채 선수 교환해도 예전 팀으로 기록되지 않게)

## 카톡 봇
- `bot/messengerbot.js`: 메신저봇R(안드로이드 알림 자동응답, 레거시 `response(room, msg, sender, isGroupChat, replier)`, Rhino라 ES5) 스크립트. Firestore REST를 `org.jsoup.Jsoup`으로 읽고, 쓰기는 참가 명단 `series/roster`와 `!등록`의 새 선수만(`:commit` + `appendMissingElements`/`removeAllFromArray`로 원자적). 명령 `!도움` `!순위` `!팀` `!전적 이름`(이름·AKA) `!사이트` `!내전 [메모]`(모집 시작: 명단을 새로 열고 보낸 사람은 바로 참가. 이미 모집 중이면 명단만 보여 주고 `!내전 새로`로 다시 시작) `!참가`/`!불참`(모집 중일 때만. 인자 없으면 보낸 사람 카톡 이름, 있으면 그 이름들. 인자가 하나도 이름이 아니면 `!참가`는 본인 신청 + 안내, `!불참`은 실패(남을 잘못 빼지 않게). 보낸 사람을 포함 일치(느슨한 규칙)로만 찾았으면 인식 결과를 안내. 이름 찾기는 `parsePaste`와 같은 규칙, 보낸 사람은 카톡 이름 안에 든 가장 긴 이름도 인정) `!명단`(먼저 온 10명 + 대기, 10명 차면 알림, 불참 시 대기에서 올라온 사람 표시) `!독려`(모집 중 남은 자리·시간·참가자 + 최근 30일(`players.ts`) 안에 뛰거나 등록한 사람 중 미신청자를 `오늘 되시나요?`로 나열. 오늘 `!불참`한 사람(`out`)은 뺌. 10명이면 모집 완료 안내. 자리가 남았으면 내전 명언 `CHEERS` 16개 중 하나를 따옴표로 붙임) `!시간 22시30분`(붙여 써도 됨. 모집 중 명단의 `note`만 `updateMask`로 변경, 인자 없으면 현재 시간. 명단 제목 `[오늘 내전 {note}]`에 표시) `!등록 이름 [티어] [포지션 최대 2]`(사이트 `fresh`와 같은 모양으로 `players`에 새 문서, 티어 기본 실버 1000, 이름·AKA 중복 거부, `currentDocument.exists:false`)
- `series/roster`: `{day, open, ids[], out[], note, by, ts}`(`out`: 오늘 `!불참`한 사람. `!참가`하면 빠지고 `!내전`으로 새로 열면 비움). 모집 중 = `open` + `day`가 오늘(한국 시간 오전 6시 기준 날짜 `rosterDay`, 봇과 사이트 같은 식). 날이 바뀌면 자동으로 모집 끝. 사이트 팀 짜기 `카톡 명단 불러오기`(`#btnRoster`, Firebase일 때만 보임, `repo.roster()`)가 오늘 명단 앞 10명을 참가자로 선택(삭제된 선수 제외)
- 같은 메시지가 두 카톡 계정(내 계정 + 보안 폴더 봇 계정)으로 들어오면 `dup`(보낸 사람|메시지, 5초, `ConcurrentHashMap.putIfAbsent`)으로 한 번만 답함. 먼저 온 쪽 계정으로 답장
- 읽기 `fetchJson`: 404는 `{}`, 네트워크·서버 오류는 최대 3번 시도 후 예외(삼키지 않음 → `불러오지 못했습니다`). `commit`은 다시 시도하지 않음(응답 body는 읽어 연결 정리). 쓰기 뒤 명단 다시 읽기는 `rosterAfter(예상 명단)`: 실패해도 예상 명단으로 보여 줌(예전엔 빈 명단 `[오늘 내전] 0/10`이 나옴)
- `ROOMS`로 반응할 방 제한(이름 일부 일치). 단, 현재 카톡/메신저봇R 조합은 단톡방 room이 보낸 사람 이름으로 와서 비워 둬야 함. node 테스트용 `module.exports {handle, setFetch, setCommit}`

## 알고리즘
- 시작 MMR: 아이언 700, 브론즈 850, 실버 1000, 골드 1150, 플래티넘 1300, 에메랄드 1450, 다이아 이상 1600
- 팀 MMR = 평균. 기대 승률 `E = 1 / (1 + 10^((Rb - Ra) / 400))`
- 증감 = `round(K × 가속 × (결과 − E))`, 결과는 승 1 / 패 0. K는 10판 미만 48, 이후 32. E는 팀 평균끼리 비교(개인 MMR vs 상대 평균 방식은 균형 판에서 점수가 평균으로 몰려 쓰지 않음)
- 용맹의 방패(비선호 포지션 감점 완화): 선호 포지션이 있는 선수가 그 밖으로 배정돼(`isOffRole`, 배정은 `series.roles`) 지면 감점 ×0.5 (가속 적용 후). 이길 때는 그대로. 팀 카드 선수 옆에 `방패`, 위쪽 요약에 `용맹의 방패 n명` 표시
- 방패 끄기: 시리즈 문서 `noShield`(시리즈 화면 `#btnShield` 방장만, 세트 중에도 전환, 다음 기록부터 적용). 끄면 `computeDeltas`에 roles 대신 `{}`. 새 시리즈 기본값은 기기별 `localStorage` `mmr-shield`
- 가속 `streakMult`: 세트 기준(`setStreak`) n연승(n≥2) 중 승리 또는 n연패 중 패배면 ×(1+0.1n), 상한 없음(10연속 ×2). 그 외 ×1. 이름은 연승가속/연패가속. 팀 카드에 `연승가속 ×1.n` 표시
- 팀 분할(`pickSplit`): 선택 인원(2~10, 짝수)의 모든 반분 조합(10명이면 126개, 0번 선수는 항상 A팀) 중 평균 차이가 최소 + `POS_SLACK`(30) 이내인 것만 후보. 후보마다 `assignRoles(ids, prefs, mmr, avoid)`로 팀 내 포지션 배정(우선순위: 기피 배정 최소(비용 1000) → 비선호 최소 → 주 포지션 최대 → 겹치면 MMR 높은 선수 우선) 후 불균형 점수 `splitCost`를 계산해 가장 낮은 것 + 5점 이내 상위 8개 중 무작위. 직전과 같은 조합은 피함. 블루/레드는 무작위 배정
- 불균형 점수 = 평균 차이(비선호 포지션 선수는 `OFF_PENALTY` 50 낮게 계산) + `SPLIT_W.lane` 0.2 × 같은 포지션끼리 차이 평균 + `spread` 0.1 × 양 팀 최고점·최저점 차이 평균 + `off` 10 × 비선호 배정 인원 + `avoid` 40 × 기피 포지션 배정 인원(그 선수는 실력을 `OFF_PENALTY`×2 낮게 계산) + `rep` 0.5 × 최근 시리즈 2개에서 같은 팀이었던 쌍(직전 1, 그 전 0.5. `makeSplit`이 `repo.matches`에서 전달). 화면의 평균 차이·예상 승률은 실제 MMR 그대로
- 포지션 키 `top`/`jungle`/`mid`/`adc`/`support`. MMR은 포지션과 무관하게 하나

- 이스터에그(사용법에 안 적음): 리플레이·결과창 stats의 `extra` `펜타킬` 1번당 MMR +`PENTA_BONUS`(5). 일괄 기록 시 `deltas`에 포함하고 `matches.pentaBonus{id:점수}` 기록, 나중에 통계를 붙일 때는 `awardPenta`로 차액만 지급(중복 없음). deltas에 들어가 삭제·복원 시 함께 움직임. 기록 카드에 `펜타` 딱지

## 화면 구성
- 접속 시 이름 선택(`#whoami` 전체 화면, `renderWhoami`): 기억하지 않음(sessionStorage `mmr-me`, 탭을 닫으면 다시 물음), `게스트`=`guest`(repo 쓰기 메서드를 감싸 전부 거부, code `guest`. 선수 추가도 불가), 상단 `#btnMe`(로그인 중이면 이름) → 작은 메뉴 `#meMenu`(`다른 이름으로 로그인` / `로그아웃`: 알림 후 로그인 화면). `state.me`/`meName()`으로 내 칩·순위 줄·슬롯 강조, 경기 `by`·휴지통 `deletedBy`·`mmrLog[].by`에 이름 기록(보안 아님)
- 포지션 표시는 롤 라인 아이콘 `posIcon(k)`(CommunityDragon `icon-position-*.png`, 실패 시 글자): 드래프트 필터 `.dpf`, 슬롯 선호 2칸 `.dspells`(선호 없음은 첫 칸에 `fill` 상관없음 아이콘), 시리즈 슬롯 배정 포지션(아이콘+글자), 기록 카드 `.role`
- 순위 1위(`kingId`: 한 세트 이상 뛴 선수 중 MMR 최고, 동점은 가나다순)는 모든 화면에서 황금 이름(`royalName`: 왕관 + 반짝이는 이름). 팀 짜기 칩(`.royal-chip`), 팀 카드, 기록 카드, 선수 목록, 순위 줄, 통계 카드
- 딱지(배치·비겁자·방패·연승가속/연패가속·펜타)는 `data-tip`에 설명. 누르면 말풍선(`.tip-pop`, document 캡처 클릭)으로 표시, 바깥 클릭·스크롤·탭 이동 시 닫힘. 새 딱지도 `data-tip`으로
- 상단 `음악` 버튼(`#btnMusic`): YouTube `MUSIC_ID` 플레이어(`#music` iframe, `enablejsapi=1`, 로드 후 postMessage `setVolume` `MUSIC_VOL`=20)를 켜고 끔. `#btnMusicFold` 접기는 플레이어를 1px로 숨겨 소리 유지. 탭 이동해도 유지
- 탭은 hash 라우팅: `#teams`, `#ranking`, `#history`, `#stats`, `#players`. 상단 `사용법` 버튼 → `#help`(탭 줄에는 없음. 시작하기 3단계 카드 `.help-steps` + 접히는 단락 `details.help-sec`, 용어는 `dl.help-dl`). 기능을 바꾸면 사용법 문구도 같이 고칠 것
- 지각: 진행 중 시리즈 화면 승리 버튼 아래 `#lateSel` + `#lateAmt`(`LATE_OPTIONS` 10/20/30, 기본 10) + `#btnLate`(2단계 확인) → 즉시 MMR −점수, `lates` +1, `lateLog`에 추가. 경기 기록과 무관(기록 탭에 안 남음). 취소는 선수 편집 패널 `지각 1회 취소`(마지막 점수만큼 +, `lateLog` 없으면 30으로 간주). 순위·선수 목록에 빨간 `지각 n` 딱지(`lateTag`, data-tip)
- 카톡 글 붙여넣기(`#pasteBox`, `parsePaste`): 공백·쉼표·줄바꿈으로 나눈 단어 중 등록된 선수 이름이나 AKA(`aliases`, 편집 패널)과 같은 것만 골라 선택을 교체(성+이름 `김강래`→강래, 앞뒤에 붙은 포지션 단어 `PASTE_POS_WORDS` 떼기 `원딜강래`·`강래원딜`→강래, `@멘션`은 카톡 이름 안에 포함된 가장 긴 이름. 후보가 여럿이면 인정 안 함. @멘션이 있으면 @단어만 없음으로 알림)(최대 10명, 시리즈 중 불가). 없는 한글/영문 2글자 이상 단어는 `선수 목록에 없음`으로 알리고, 아래 `찾지 못한 이름`(`state.pasteUnknown`, `renderPasteMap`)에서 선수를 고르면 그 선수 `aliases`에 추가 + 선택
- 팀 짜기: 참가자 선택 칩 → `자동`(`#btnSplit`) 또는 `토너먼트 드래프트`(`#btnManual`→`#draft`, `state.draft{cap,picks}`: 블루·레드 팀장 선택 후 `draftOrder` 블루부터 1·2·2·…·나머지 번갈아 지명, 화면은 챔피언 선택 분위기(전용 토큰 `--d-*`, `.dbanner` 제목 + `DRAFT_SEC` 60초 타이머 `tickDraft`(0초면 남은 선수 중 무작위 자동 지명, 팀장 선정 포함. 팀 짜기 탭이 안 보이는 동안은 멈춤), `.dboard` 양옆 팀 슬롯 `.dslot`(선호 포지션 2칸 `.dspells`, 원형, 차례 칸에 남은 초)·가운데 포지션 필터(`d.pos`, 상관없음 포함)·정렬(`d.sort`)·검색(`d.q`, `filterDraft`) + 지명 그리드 `.dtile`, `준비 완료`=시작, `종료`=취소, 폰은 슬롯 위·그리드 아래), 되돌리기 가능 → `이 팀으로 시작`, 포지션은 `rolesFor` 자동) → 선수를 누른 뒤 같은 팀 선수를 누르면 포지션만 교환(시리즈 중 언제나, `series.roles` 갱신), 상대 팀 선수면 팀 교환(1세트 전에만, 서로의 포지션을 그대로 넘겨받음) → 시리즈 화면 `#result`도 드래프트와 같은 픽창 레이아웃(`.dbanner` 세트·점수, 승률 막대, `.dboard` 양옆 팀 슬롯 `.dslot[data-swap]`(교환 선택 중은 `.cur`), 가운데 `.dmid`에 피어리스 밴(`fearlessHtml`: 같은 sid 경기 stats의 챔피언을 배정 포지션별 줄로(없으면 기타), 흑백 + 빨간 사선, 테두리는 쓴 선수 팀, 통계 없는 세트 수 표시) + 승리·종료·리플레이, 지각·교체는 보드 아래 `.dextra`, 폰은 슬롯 위·버튼 아래. 슬롯은 포지션 위·이름 아래, 배정 포지션, 기피 배정은 빨간 `기피` 딱지, 비선호 배정은 금색, 선수별 예상 증감 `.dexp`(이름 아래 이기면/지면, `computeDeltas`로 계산해 배치·가속·방패 반영)) → 다시 짜기(`makeSplit(ids)`: 기기별 참가자 선택이 아니라 지금 팀 선수로 다시 짜고 선택도 맞춤) / 블루 승리 / 레드 승리. `초기화`(2단계 확인)는 참가자 선택·같은 팀/다른 팀 조건·짜인 팀(진행 중 시리즈)을 지움. 기록·MMR은 유지
- 순위: 한 세트도 안 뛴 선수(games 0)는 숨김(표 아래에 인원 안내, 위쪽 안내는 `배치 딱지 = 10판 미만 (점수 1.5배)`). 정렬 `#rankSort`(`RANK_SORTS`: MMR·세트 승수·세트 승률·시리즈 승수·시리즈 승률, 같으면 MMR → 이름, 승률은 같으면 판수 많은 쪽. 기기별 `localStorage` `mmr-rank-sort`, 기본 MMR). 시리즈 전적·세트 전적 칸 아래 줄에 각 승률(`.rate`), 연속(시리즈 기준 2연승/2연패 이상), 황금 줄은 정렬과 무관하게 MMR 1위(`kingId`), 배치(10판 미만) 표시, 선호 포지션이 1개(주 포지션만)면 빨간 `비겁자` 딱지. 1위 줄은 전부 금색 + 빛이 지나가는 배경(`royal-sweep`), 이름 반짝임(`.royal`), 떠오르는 왕관(♛). reduced-motion이면 정지. 토큰 `--gold-shine`, `--gold-glint`
- 기록: 최근 30경기, 선수별 증감(stats 챔피언이 있으면 이름 앞에 작은 초상화 `.mpic`, `champPic`), 경기별 삭제(2단계 확인, 휴지통으로), 휴지통(복원/완전 삭제)
- 통계: 선수 카드는 순위와 같은 MMR 내림차순, 순위 1위는 황금 카드(`.royal-card`, 같은 반짝임). 탭을 열 때 `repo.allMatches()`로 전체 경기를 받아 `aggregateStats`(결과창 stats 있는 경기만)로 집계. 선수별 카드(판수·승률, 평균 K/D/A·KDA 비율, 평균 CS·골드·딜, 모스트 챔피언 3)와 많이 나온 챔피언 전부(둘 다 초상화 `mpicHtml`)
- 선수: 개별 추가(선호 포지션 선택), 이름 일괄 추가(줄바꿈/쉼표), 편집 패널(이름, MMR, 선호 포지션, 롤 닉네임 `riotNames` 쉼표 구분), 목록에 닉네임 없음 표시, 삭제(2단계 확인, 진행 중 시리즈에 있는 선수는 불가. 로그인한 선수가 삭제되면 자동 로그아웃)

## 알려진 한계
- 라인별 MMR 없음 (선호 포지션만 반영, MMR은 하나)
- 아티팩트 db/local 모드는 쓰기가 원자적이지 않음 (Firebase만 transaction)
- 선수 동시 편집은 마지막 저장이 남음(MMR은 직접 바꿨을 때만 덮어씀)
- 20명이 동시에 두 판을 돌리는 상황은 고려하지 않음 (한 판 최대 10명)
- Firestore 규칙이 공개라 링크를 아는 누구나 데이터를 지우거나 바꿀 수 있음

## 다음 작업 후보 (우선순위 순)
1. (완료) 선호 포지션 최대 2개 입력, 팀 분할 시 포지션 배정 반영. 라인별 MMR은 보류
2. (완료) 같은 팀 / 다른 팀 지정
3. 20명 중 10명 로테이션 추천 (오늘 적게 뛴 사람 우선)
4. 경기 MVP 가산점 (선택 입력)
   - 보류: 리플레이 성적 가속. 같은 포지션 맞상대와 비율 지표(킬 관여·딜 비중·분당 CS·분당 시야·데스 비중·탱킹 비중)를 포지션별 가중치로 비교해 −1~+1 점수 → 증감 배율 최대 ±20%(승리 시 ×1.2~0.8, 패배 시 감점 ×0.8~1.2). 리플레이로 기록한 세트만 적용 가능
5. (완료) Firebase Firestore 지원
6. (완료) 중복 기록 방지 (Firebase transaction)

## 확인 방법
- 구문: `node --check`로 `<script>` 내용 검사
- 로직: `// ---------- 순수 로직` ~ `// ---------- 저장소` 구간(`expected`, `splitAll`, `pickSplit`, `computeDeltas`)을 따로 떼어 샘플 선수로 실행
- 화면: 폰 폭(약 400px)과 데스크톱에서 확인
