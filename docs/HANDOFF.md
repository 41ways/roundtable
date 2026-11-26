# 원탁 인계 문서

## 1. 위치와 실행
- 폴더 `~/projects/roundtable`, 저장소 `41ways/roundtable`, 주소 https://41ways.github.io/roundtable/ (GitHub Pages, main 푸시하면 배포).
- 시작은 `~/workspace/bonghwa`(봉화, 산골 봉수대 테마)였다. 2026-11-27 아서왕 테마로 바꾸고 이 저장소로 옮김. 봉화 원본은 `~/workspace/bonghwa/_bonghwa_backup/`.
- 로컬 확인: `~/projects/.claude/launch.json` 의 `roundtable`(python http.server, 8872).
- 빌드 없음. `index.html` 한 장에 화면·규칙·통계 조각이 다 들어 있다.

## 2. 그림
- 전부 Gemini(크롬)로 새로 그렸다. 원작 아발론 그림은 쓰지 않는다. 프롬프트에 원작 이름을 넣지 않는다.
- 원본 PNG 는 `art/raw/`(깃에는 안 올림, 이 맥에만 있음). 게임용은 `art/*.webp`.
- `python3 tools/build_art.py` 가 원본 → webp 를 만든다: 오른쪽 아래 Gemini 반짝이(W-120, H-120) 덮기, 그림 속에 따로 그려진 카드 판 잘라 내기, 방패·인장·왕관은 남색 바탕 빼기.
- 그림을 바꾸면 `index.html` 의 `const V` (지금 "r2") 를 올려야 태블릿 캐시가 새로 받는다. CSS 안에 직접 쓴 주소(table·token·back)의 `?v=` 도 같이.
- 둘째 손질(2026-11-27)에 더한 그림: `art/raw/stage/` 의 table(위에서 본 원탁)·token(원정대 표식)·depart(출정)·ret_ok·ret_fail(원정 결과 배경). build_art.py 맨 아래 `disc()` 가 동그란 것을 오려 낸다.
- 시안 5종: `docs/mockups/` (1 모던 카드 ← 지금 쓰는 그림체, 2 스테인드글라스, 3 채색 필사본, 4 다크 유화, 5 수채 동화). 원본은 `art/raw/styles/`.

### Gemini 로 그림 뽑는 요령 (2026-11-27 기준)
- 한 대화에서 여러 장 뽑으면 6~7장째부터 "문제가 생겼다"며 거절한다 → **그림 한 장마다 새 채팅**, 프롬프트 앞에 그림체 문장을 매번 붙인다:
  `Art style: modern premium board game card art, clean semi-flat digital painting, crisp shapes, soft rim light, gentle painterly texture. Square 1:1, the painting fills the entire canvas edge to edge (do not draw a card, frame, panel or margin), no text.`
- '원본 크기 다운로드'는 연달아 누르면 크롬이 여러 파일 자동 다운로드를 막는다. 대신 그림의 '이미지 복사' 단추를 실제 클릭(JS 클릭 말고)하고 `tools/clip.sh 이름` 으로 클립보드를 `art/raw/이름.png` 로 저장했다.
- "full canvas" 라고 해도 카드 판을 그려 넣는 경우가 많다 → build_art.py 가 판을 찾아 잘라 낸다.

## 3. 화면 흐름 (S.g.step)
`setup → reveal → team → vote → voteResult → mission → missionReveal → (lady) → … → assassin → end`
- 역할 키는 봉화 때 이름을 그대로 쓴다: guard 원탁 기사, star 멀린, watch 퍼시벌, spy 반역 기사, assassin 자객, wisp 모르가나, newmoon 모드레드, wander 아그라베인.
- 원정 카드 값은 `ok`/`fail`, 원정 결과는 `g.quests[r].result` = `ok`/`fail`.
- 저장: localStorage `roundtable.v1`(판), `roundtable.pref`(소리).
- 되돌리기: `snap()` 이 공개 단계(team·vote·voteResult)에서만 S.g 를 쌓는다. 비밀 단계에 들어가면 비운다.
- 호수의 여인: `g.lady = {holder, past, log, pick}`. 둘째·셋째·넷째 원정 뒤(`LADY_AFTER = [1,2,3]`).
- 결과 화면은 같은 원정이면 카드만 뒤집고 다시 그리지 않는다(다시 그리면 깜빡이고 뒤집기 움직임이 사라진다).

## 3-1. 판 화면 (둘째 손질)
- 판 중에는 가운데 **원탁**(`#stage`)에 모두가 둘러앉는다. 자리는 시계 방향, 위가 1번. 옆 칸은 원정 줄(`#qtrack`)·할 일(`#dock`)·연대기(`#chron`). 900px 아래에선 원정 줄 → 탁자 → 할 일 → 연대기 순.
- 탁자는 한 번 만들고 상태만 바꾼다(`stageSkeleton` → `renderStage`). 다시 그리면 왕관·표식 움직임이 끊긴다. 탁자 크기는 container query(`cqw`).
- 왕관·호수의 여인은 `.orbit` 을 돌려 탁자 둘레를 따라 옮긴다(`orbitTo`, 가까운 쪽으로).
- 표 공개: 대장부터 인장이 차례로 찍히고(`--d`), 가운데에 가결/부결 도장.
- 장면 연출은 `cine()`(누르면 넘어감)·`band()`(원정 시작 띠)·`sparks()`·`flash()`. 출정, 반역자 공개, 자객 지목이 cine.
- 원정 결과는 `runReveal()`: 섞기 → 한 장씩, 뒤로 갈수록 오래 끌며 심장 소리 → 판정 도장 + 배경 장면. 카드는 충성 먼저, 배신 뒤로 놓는다(박자는 카드 내용과 상관없이 같아서 미리 새지 않음). 공개 중 화면을 누르면 빨리 감기.
- 시험할 때 `__rt.speed(0.3)` 으로 연출을 빠르게.

## 4. 봉화에서 바뀐 것
- 아서왕 테마, 새 그림 25장(역할 12·뒷면·충성/배신·인장 2·방패 3·왕관·호수의 여인·성 배경·승리·패배).
- 역할 카드를 길게 누르는 동안만 보기, 역할마다 요령 한 줄.
- 호수의 여인(선택), 토론 타이머(선택), 되돌리기, 합성 효과음(켜고 끄기), 화면 꺼짐 방지.
- 원정대 인원을 넘게 고르면 안내, 표 기록에 '나머지 찬성/반대', 4번 부결 뒤 경고.
- 마지막 지목 때 반역자 전원 공개, 끝 화면에 장면 그림·원정 기록 다섯 칸.
- 결과 카드 뒤집기 깜빡임 수정, 폰 화면 맞춤(뷰포트), 공유 썸네일 `art/og.jpg`.
- 공통 통계·오류 조각(GoatCounter path `roundtable`, norara-errors `/ev` start·end).

## 5. 남은 것 / 다음에 할 것
- 각자 폰 모드(라이어 게임처럼 코드로 역할만 각자 폰에서 보기) 또는 온라인판(워커 서버) — 지금은 태블릿 하나 돌려 쓰기만.
- 실제 사람들과 한 판 해 보고 문구·속도 다듬기. 실기기(아이패드) 길게 누르기 확인은 아직.
- 허브(41ways/norara) 카드 등록돼 있음(NEW). 저장소 공개.
