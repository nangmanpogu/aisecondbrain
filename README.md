# AI SECOND BRAIN

AI SECOND BRAIN 노션 템플릿을 Claude Code 에서 쓰는 플러그인이에요. Claude 가 노션의 할 일과 아젠다를 읽고 써요. 할 일 번호(SB-1)를 말하면 그 일을 이어서 하고, 한 일을 노션에 남겨요.

쓰려면 라이선스 키가 있어야 해요. 결제한 뒤 사용법 페이지에서 결제한 휴대폰 번호로 바로 받아요.

## 설치

Claude Code 에서 차례로 보내요.

```
/plugin marketplace add nangmanpogu/aisecondbrain
/plugin install aisecondbrain@aisecondbrain
```

Claude Code 를 다시 연 뒤 라이선스 키로 연결해요. 컴퓨터에 Node.js 가 없으면 연결하면서 Claude 가 깔아 줘요.

```
/aisecondbrain:연결 asb2.…
```

브라우저에 노션 화면이 열려요. **「개발자가 제공한 템플릿 사용」** 을 고르고 **「액세스 허용」** 을 누르면 내 노션에 AI SECOND BRAIN 페이지가 생겨요.

## 쓰는 법

| 이렇게 말해요                     | Claude 가 하는 일                                                           |
| --------------------------------- | --------------------------------------------------------------------------- |
| 「블로그 글 쓰기 할 일 만들어줘」 | 할 일을 만들고 번호를 알려 줘요                                             |
| 「SB-3 하자」                     | 그 일의 내용과 지난 기록을 읽고 이어서 해요. 시작 전이면 진행 중으로 바꿔요 |
| (일하는 중)                       | 의미 있는 진척이 생길 때마다 노션의 Progress 에 남겨요                      |
| 「다 됐어」                       | 확인을 마치면 완료로 바꿔요                                                 |
| 「진행 중인 일 보여줘」           | 진행 중인 일을 중요도 순으로 보여 줘요                                      |
| 「이 대화 SB-3 에 기록해줘」      | 대화를 토글 하나로 페이지 끝에 붙여요                                       |

## 개인 정보

- 연결 정보(노션 토큰)는 이 컴퓨터의 `~/.config/aisecondbrain/config.json`(Windows 는 `%APPDATA%\aisecondbrain`)에만 저장돼요.
- 노션 내용은 우리 서버를 거치지 않아요. 우리 서버는 처음 연결할 때 노션 승인을 토큰으로 바꾸고, 하루 한 번 라이선스 키가 아직 유효한지 확인하는 일만 해요.
- 연결을 끊으려면 노션의 설정 → 연결에서 AI SECOND BRAIN 을 지워요.

## 업데이트

```
/plugin marketplace update aisecondbrain
```

`/plugin` 의 마켓플레이스 화면에서 자동 업데이트를 켜 두면 새 버전을 저절로 받아요.
