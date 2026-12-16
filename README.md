# securities-a11y-skill

`securities-a11y-skill`은 iOS·Android 기반 증권 앱의 네이티브 화면과 웹뷰를 설계하고 점검할 때 쓰는 Agent Skill입니다.

현재는 iOS의 VoiceOver와 Android의 TalkBack 사용자가 겪는 접근성 문제를 중심으로 다룹니다.

만약 주문 화면에서 수량을 한 자리 지울 때 가격까지 다시 들린다면, 가격과 수량 입력창에 각각 이름이 있어도 어느 값이 바뀌었는지 헷갈릴 수 있습니다. 이 스킬은 에이전트가 화면에서 사용자의 조작을 재현하고 관련 코드를 살펴보며 문제의 원인과 개선 방법을 찾도록 돕습니다.

- **개발자**는 어떤 상황에서 사용자가 막히는지, 앱이 어떤 동작을 제공해야 하는지, 어떤 방식으로 개선할 수 있는지 참고할 수 있습니다.
- **QA 담당자**는 점검할 조작과 기대 결과를 찾고, 현재 앱에서 발견한 문제를 재현할 수 있도록 기록할 수 있습니다.

## 빠른 시작

프로젝트에서 다음 명령을 실행하고 사용할 에이전트를 선택합니다.

```sh
npx skills add toss/securities-a11y-skill --skill securities-a11y-skill
```

## 점검 환경 준비하기

**에이전트가 화면을 직접 조작하고 같은 버전의 코드도 읽을 수 있는 환경을 권장합니다.** 점검할 화면은 사용자가 직접 준비합니다. 화면이나 코드 중 한쪽만 제공해도 확인할 수 있는 범위에서 점검합니다.

화면 점검에는 버튼을 누르고 값을 입력한 뒤 화면과 접근성 트리의 변화를 확인할 수 있는 도구가 유용합니다.

필요한 기능을 지원하는 도구라면 무엇이든 사용할 수 있습니다. 아직 도구를 정하지 않았다면 아래 추천 목록을 참고해 보세요.

| 점검 환경 | 명령줄(CLI) | MCP 서버 |
| --- | --- | --- |
| 웹 브라우저 | [agent-browser](https://agent-browser.dev/introduction) | [Playwright MCP](https://github.com/microsoft/playwright-mcp) |
| iOS·Android 앱 | [agent-device](https://agent-device.dev/docs/introduction) | [Mobile MCP](https://github.com/mobile-next/mobile-mcp) |

## 에이전트에 점검 요청하기

점검할 화면만 알려 줘도 됩니다. 특히 확인하고 싶은 동작이나 사용 환경이 있다면 함께 적습니다.

Codex에서는 다음과 같이 요청합니다. Claude Code에서는 `$securities-a11y-skill`을 `/securities-a11y-skill`로 바꿉니다.

```text
$securities-a11y-skill 이 주문 화면의 접근성을 점검해 줘.
```

에이전트는 주문 화면과 관련 코드를 살펴보고 점검할 항목을 찾습니다. 만약 가격과 수량을 같은 키패드로 입력하는 화면이라면, 수량을 수정해도 가격이 유지되는지 확인합니다. 스크린리더로는 바뀐 수량만 한 번 들리는지 점검합니다. [접근성 검증 방법](references/qa.md)

## 가이드 직접 읽기

스킬을 설치하지 않아도 GitHub에서 가이드를 읽을 수 있습니다. 아래에서 겪고 있는 문제를 선택하면 개선 방법과 확인 절차를 볼 수 있습니다.

- [주문 수량을 바꿀 때마다 가격까지 다시 읽어요](guides/patterns/order-entry.md#값을-고칠-때-바뀐-내용만-듣기)
- [시세가 바뀔 때마다 읽던 위치를 잃어요](guides/patterns/live-quotes.md#시세가-갱신돼도-탐색을-이어-가기)
- [모달을 열어도 스크린리더가 뒤에 가려진 화면까지 읽어요](guides/components/overlays.md#모달이-열린-동안-배경-탐색과-조작을-막기)
- [약관에 ‘예’와 ‘아니요’가 반복돼서 어느 조항에 답하는지 모르겠어요](guides/patterns/terms-responses.md#조항별-응답을-고르고-바꾸기)

다른 화면은 [전체 가이드 목차](SKILL.md#항목-선택)에서 업무나 UI별로 찾아볼 수 있습니다.

## 라이선스

`securities-a11y-skill`은 [MIT 라이선스](LICENSE.md)로 배포합니다.
