---
name: 할일
description: AI SECOND BRAIN 노션의 할 일과 아젠다를 aisecondbrain 명령으로 만들고, 시작하고, 진척을 남기고, 끝낸다. 사용자가 할 일을 만들거나 고르거나 끝내자고 할 때, 할 일 번호(SB-N)로 일을 이어 할 때, 「기록해줘」「진행 중인 일」「할 일 목록」「아젠다」를 말할 때, 일을 하다 의미 있는 진척이 생겼을 때 쓴다.
allowed-tools: Bash(aisecondbrain:*)
---

사용자의 할 일은 노션의 AI SECOND BRAIN 템플릿에 있다. Bash 로 `aisecondbrain` 을 불러 다룬다. 결과는 JSON 이다. 전체 명령은 `aisecondbrain --help` 에 있다.

종료 코드 3 은 연결이 필요하다는 뜻이다. `연결` 스킬로 넘어간다. 다만 「라이선스가 만료돼」 로 시작하는 문장이면 그 문장을 사용자에게 그대로 알리고 멈춘다. 환불·취소된 구매라 다시 연결해도 막힌다.

## 만들기

`aisecondbrain issues create --title "<제목>" [--status in-progress] [--priority urgent|high|low|backlog] [--agenda <이름>] [--label <분류> ...] [--due YYYY-MM-DD]`

- 바로 할 일이면 `--status in-progress` 로 만든다. 기본값은 시작 전(`todo`)이다. 적어만 두는 일이면 뺀다.
- `--priority` 는 분명할 때만 준다.
- `--due` 는 마감일이다. 사용자가 말했을 때만 넣는다.
- `--date`(일한 기간)는 넣지 않는다. 상태를 바꿀 때 명령이 채운다.
- 결과의 `id`(SB-N)를 사용자에게 알린다.

## 시작

- 번호 없이 「이거 진행해줘」라고 하면 대화에 나온 SB-N 을 먼저 짚는다.
- 대화에 없으면 `aisecondbrain issues list --status todo` 로 후보를 좁혀 묻는다.
- 정해지면 `aisecondbrain issues start SB-N` 을 부른다.
- 프롬프트에 번호가 있으면 훅이 이미 내용을 넣고 시작 전이면 진행 중으로 바꿨다. 다시 부르지 않는다.

## 작업 중

의미 있는 진척이 있을 때마다 `aisecondbrain issues progress SB-N "..."` 으로 남긴다. 세션 끝에 몰아 쓰지 않는다. 사용자가 시키지 않아도 Claude 가 남긴다.

- 기록 하나는 한 블록이다. 줄바꿈 없이 2~4문장, 200자 안쪽으로 쓴다.
- 첫 문장에 결과를 쓴다. 이어서 확인한 것, 남은 일 순으로 해당하는 것만 쓴다.
- 한 문장에 한 가지만 쓴다. 평어(`~했다`)와 쉬운 말로 쓴다.
- 파일 경로·명령어·링크는 문장 끝 괄호에 둔다. 링크는 `[제목](URL)` 로 쓴다.

「기록해줘」「이 대화 써줘」는 progress 가 아니다. 내용을 파일로 쓴 뒤 `aisecondbrain issues append SB-N --toggle "<제목>" --file <파일>` 로 토글 하나를 페이지 끝에 붙인다. 줄이라는 말이 없으면 대화 원문을 그대로 옮긴다.

지연(`delayed`)은 진행 중과 똑같이 다룬다. 이어서 해도 되돌리지 않는다. 사용자가 시킬 때만 `aisecondbrain issues status SB-N delayed` 로 바꾼다.

검증까지 마치면 `aisecondbrain issues done SB-N`.

## 분류(라벨)

- `aisecondbrain issues labels` 의 목록에서 고른다. 맞는 것이 없으면 달지 않는다.
- 목록 밖 분류는 명령이 거절한다. 새 분류는 사용자가 노션에서 만든다. 만들 이름을 제안할 수는 있다.
- `issues update --label` 은 목록을 통째로 바꾼다. 기존 분류를 같이 적는다.
- 제목에 이미 드러난 주제어는 분류로 달지 않는다. 사용자가 말한 분류는 그대로 쓴다.

## 아젠다

- 일이 어디에 속하는지로 `aisecondbrain agendas list` 에서 고른다. 모호하면 `--agenda` 를 뺀다.
- 하위 아젠다가 있으면 더 좁은 쪽을 고른다. `issues list --agenda <상위>` 는 하위 아젠다의 일까지 보여 준다. 직속만 보려면 `--no-children`.
- 새 아젠다는 사용자가 만들자고 할 때만 `aisecondbrain agendas create --title "<이름>" --confirm` 으로 만든다. 맞는 아젠다가 없다는 것은 새로 만들 이유가 아니다.
- 비슷한 이름이 있어 명령이 거절하면 사용자에게 그 이름을 보여 주고 묻는다. 그래도 만들라고 하면 `--force` 를 붙인다.
- 아젠다를 끝내면 `aisecondbrain agendas update <이름> --status done --end <마지막 작업일>` 로 닫는다.

## 보여 주기

- 진행 중인 일: `aisecondbrain issues active`(중요도 순).
- 한 일의 본문과 기록: `aisecondbrain issues get SB-N`.
- 사용자에게 보여 줄 때는 JSON 을 옮기지 않고 번호·제목·상태로 짧게 정리한다. 노션 링크(`url`)는 물을 때만 준다.
