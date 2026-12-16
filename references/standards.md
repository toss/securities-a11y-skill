# 판단 근거와 적용 범위
<a name="wcag-22-근거와-증권-제품-추가-점검"></a>

앱 웹뷰의 웹 콘텐츠는 해당 WCAG 성공 기준과 이용 흐름 전체의 요구사항에 따라 점검합니다. 네이티브 화면은 플랫폼의 접근성 API와 실제 보조기술 동작으로 점검하고, WCAG를 참고할 때는 웹 이외의 소프트웨어에 적용하는 방법을 설명한 WCAG2ICT를 함께 봅니다. [WCAG 2.2 적합성 요구사항](https://www.w3.org/TR/WCAG22/#conformance-reqs) · [WCAG2ICT 적용 지침](https://www.w3.org/TR/wcag2ict-22/)

## 근거를 인용하는 방법

기대 동작은 제품에서 확인할 접근성 동작입니다. `4.1.2 A`처럼 번호와 수준이 붙으면 웹에서 해당 WCAG 2.2 성공 기준의 요구사항에 해당하는 동작입니다. 관련 표준 표의 ‘직접’은 기준이 다루는 웹 동작, ‘관련’은 판단에 참고할 기준, ‘조건부’는 표에 적힌 전제가 충족될 때 적용되는 기준을 뜻합니다. 적용 조건과 예외는 W3C 해설(Understanding), 구현 방식은 APG나 플랫폼 공식 문서에서 확인합니다.

사례의 관찰 결과는 기록된 환경과 조작 범위에서 해석합니다. ‘코드에서 확인했습니다’는 변경된 구현 범위를 뜻합니다. 수정 보고를 인용한 경우에는 기기에서 어떤 결과까지 확인했는지 함께 살핍니다. 원인 추정과 개선 제안은 대상 제품에서 확인할 단서로 사용합니다.

## 기본 컨트롤과 커스텀 UI를 고르는 기준
<a name="기본-동작과-커스텀-ui를-판단합니다"></a>

제품에 필요한 기능을 제공하는 기본 HTML 요소나 OS 표준 컨트롤을 먼저 찾습니다. 기본 입력창과 버튼은 브라우저·OS가 제공하는 역할·초점·조작을 활용할 수 있습니다. 접근 가능한 이름을 붙이고, 여러 컨트롤을 조합한 뒤에도 이용 흐름을 마칠 수 있는지 확인합니다. [W3C APG의 역할과 조작 설명](https://www.w3.org/WAI/ARIA/apg/practices/read-me-first/) · [Apple의 접근성 기본 동작](https://developer.apple.com/documentation/swiftui/accessibility-fundamentals) · [Android Compose의 접근성 의미](https://developer.android.com/develop/ui/compose/accessibility/semantics)

기본 컨트롤에 스타일을 적용할 때는 기존 접근성 동작을 유지합니다. 동작을 커스텀하면 대체한 범위에서 사용자가 기대하는 접근성 동작을 제품 코드로 구현합니다. 해당 기능의 이름·역할·상태·값, 초점과 탐색 순서, 스크린리더·키보드 등 대상 입력 수단으로 실행하는 방법, 조작 뒤 결과를 확인하는 방법을 살핍니다. 대상 웹·앱에서 실제 조작을 실행해 사용자가 같은 일을 마칠 수 있는지 확인합니다.

주문 입력에서는 기본 입력창과 키보드를 쓰는 방법부터 검토합니다. 수량 단축 버튼이나 별도의 입력 흐름 때문에 커스텀 키패드를 쓰면, 사용자가 가격과 수량을 오갈 수 있고 현재 대상과 입력·삭제 후의 값을 알 수 있게 합니다. [주문 가격과 수량을 전환해 입력하는 방법](../guides/patterns/order-entry.md#가격과-수량-사이에서-입력-대상을-전환하기) · [점검 범위와 시작 상태](qa.md#점검-범위와-시작-상태를-확인하기)


## 이용 상황별 추가 점검 질문
<a name="사례가-부족한-증권-과업의-추가-질문"></a>

가이드 사례가 적은 이용 상황은 아래 질문을 따라 점검합니다. 성공 기준을 적용할 때는 원문과 해설에서 조건과 예외를 함께 확인합니다.

### 주문 제출·정정·취소
<a name="거래-확인수정"></a>

주문 제출·정정·취소에서 실제 거래가 바뀌기 전에 종목·수량·가격을 확인할 수 있습니까? 웹에서 금융거래를 일으키는 제출에는 되돌리기, 오류 검사와 수정 기회, 최종 제출 전 검토·수정·확인 중 하나 이상이 필요합니다.

W3C 해설은 주식 매수 수량을 잘못 입력하는 상황을 예로 듭니다. 자기 제품에서 제공하는 보호 방법을 골라, 키보드와 스크린리더로도 같은 절차를 마칠 수 있는지 확인합니다.

[3.3.4 원문](https://www.w3.org/TR/WCAG22/#error-prevention-legal-financial-data) · [Understanding](https://www.w3.org/WAI/WCAG22/Understanding/error-prevention-legal-financial-data.html)

### 오류 식별·복구

오류가 난 항목과 이유를 텍스트로 식별합니까? 수정 방법을 알 수 있고 보안·목적을 해치지 않는 경우 수정 제안을 제공합니까? 오류를 고친 뒤 거래를 계속할 수 있는지도 확인합니다.

[3.3.1 원문](https://www.w3.org/TR/WCAG22/#error-identification) · [Understanding](https://www.w3.org/WAI/WCAG22/Understanding/error-identification.html), [3.3.3 원문](https://www.w3.org/TR/WCAG22/#error-suggestion) · [Understanding](https://www.w3.org/WAI/WCAG22/Understanding/error-suggestion.html)

### 본인 확인과 계좌 개설
<a name="인증"></a>

비밀번호 기억·문자 전사 등 인지 기능 테스트가 필요한 단계에 대체 인증 방법이나 도움 수단, 또는 기준에서 허용하는 예외가 있습니까? 비밀번호 관리자·자동완성·붙여넣기를 포함해 실제 인증 경로를 확인합니다.

[3.3.8 원문](https://www.w3.org/TR/WCAG22/#accessible-authentication-minimum) · [Understanding](https://www.w3.org/WAI/WCAG22/Understanding/accessible-authentication-minimum.html)

### 세션과 입력 시간 제한
<a name="세션입력-시간제한"></a>

시간 제한을 끄거나 조정·연장할 수 있습니까? 그 방법이 없다면 실시간·필수적 제한 등 원문의 예외에 해당합니까? 스크린리더로 경고를 알아차리고 시간을 연장할 수 있는지 확인합니다.

[2.2.1 원문](https://www.w3.org/TR/WCAG22/#timing-adjustable) · [Understanding](https://www.w3.org/WAI/WCAG22/Understanding/timing-adjustable.html)

### 반복 입력

같은 프로세스에서 이미 입력하거나 제공한 정보를 자동으로 채우거나 선택할 수 있습니까? 다시 입력해야 한다면 필수성·보안·정보 유효성 예외의 근거가 있습니까?

[3.3.7 원문](https://www.w3.org/TR/WCAG22/#redundant-entry) · [Understanding](https://www.w3.org/WAI/WCAG22/Understanding/redundant-entry.html)

### 확대·화면 재배치

텍스트를 200% 확대해도 내용과 기능이 유지됩니까? 원문이 정한 좁은 뷰포트 조건에서 양방향 스크롤 없이 정보를 사용할 수 있습니까? 표·차트의 예외를 화면 전체에 확대 적용하지 않았는지 확인합니다.

[1.4.4 원문](https://www.w3.org/TR/WCAG22/#resize-text) · [Understanding](https://www.w3.org/WAI/WCAG22/Understanding/resize-text.html), [1.4.10 원문](https://www.w3.org/TR/WCAG22/#reflow) · [Understanding](https://www.w3.org/WAI/WCAG22/Understanding/reflow.html)
