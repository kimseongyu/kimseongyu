## Introduction

**사⁠용⁠자 관⁠점⁠의 서⁠비⁠스 분⁠석⁠과 프로그램 정⁠적 분⁠석 능⁠력**⁠으⁠로 사⁠용⁠자⁠와 동⁠료⁠들⁠이 믿⁠을 수 있⁠는 소⁠프⁠트⁠웨⁠어⁠를 만⁠들⁠어 갑⁠니⁠다.

SW 마⁠에⁠스⁠트⁠로 과⁠정⁠에⁠서 초⁠개⁠인⁠화 여⁠행 플⁠랫⁠폼 “여⁠로”⁠의 팀⁠장⁠으⁠로⁠서 백⁠엔⁠드, 디⁠자⁠이⁠너 팀⁠원⁠과 함⁠께 사⁠용⁠자⁠와 비⁠용 중⁠심⁠의 개⁠발 원⁠칙⁠을 세⁠웠⁠습⁠니⁠다. 데⁠이⁠터 중⁠심⁠의 서⁠비⁠스 분⁠석 역⁠량⁠으⁠로 여행 취⁠향 분⁠석 과⁠정⁠의 **전⁠환⁠율⁠을 30%⁠에⁠서 60%⁠로 개⁠선⁠하⁠며 약 1000⁠명⁠의 사⁠용⁠자⁠**를 모⁠아 운⁠영⁠했⁠습⁠니⁠다.

또⁠한 Instagram⁠과 Threads⁠와 같⁠은 실⁠사⁠용 서⁠비⁠스⁠의 불⁠편⁠함⁠을 개⁠선⁠하⁠기 위⁠해 **10⁠건 이⁠상⁠의 오⁠픈⁠소⁠스 이⁠슈⁠를 해⁠결**⁠했⁠습⁠니⁠다. 미⁠국 대⁠학 연⁠수⁠와 학⁠부 연⁠구⁠생 과⁠정⁠에⁠서 기⁠른 정⁠적 분⁠석 역⁠량⁠을 바⁠탕⁠으⁠로 문⁠제⁠를 해⁠결⁠하⁠며 동⁠료 개⁠발⁠자⁠들⁠이 신⁠뢰⁠할 수 있⁠는 코⁠드⁠를 만⁠들⁠어 왔⁠습⁠니⁠다.

## Projects

### 여로: 초개인화 여행 플랫폼 [Link↗](https://github.com/Software-Maestro-GTA)
- 소개: 사용자 사진으로 취향을 분석하고, 맞춤형 AI 여행 코스 생성부터 예약까지 연결하는 여행 플랫폼
- 역할: 팀장 / 프로덕트 기획, Frontend 개발, AI Agent 구축, 마케팅
- 성과: **실서비스 배포 및 누적 사용자 1000명 확보**

### AVALON: AI 시나리오 테스트 자동화 도구 [Link↗](https://github.com/SKALA-AXcalibur/AVALON)
- 소개:개발 문서를 분석해 테스트 대상 함수를 식별하고, AI로 시나리오 및 테스트 케이스를 자동 생성하는 도구
- 역할: Frontend 개발, AI Agent 설계
- 성과: 현업 실무자 요구사항 기반 시스템 개선

### BinAIDA: AI를 활용한 바이너리 리프터 성능 개선
- 소개: 바이너리를 저수준 표현인 LLVM IR로 변환하는 바이너리 리프터의 휴리스틱 변환 과정을 AI로 개선
- 역할: 팀장 / 바이너리 리프터 분석, 데이터 전처리
- 성과: **프로젝트 경진대회 2위**

### PLSan: 메모리 누수 탐지 도구 [Link↗](https://github.com/hygoni/precise-leak-sanitizer)
- 소개: 메모리 누수 발생 시 메모리 할당 위치만 제공하는 문제를 개선해, 실제 누수가 발생한 지점을 제공하는 도구
- 역할: 누수 탐지 규칙 구현, 정확도 테스트
- 성과: **국제 학술지 논문 제출**

## Open Source Contributions [Blog↗](https://app.notion.com/p/sunq925/3481d7341cda808abdd4c3a4e54dc487?v=3481d7341cda81ec8ba5000c6b560fa0&source=copy_link)

### meta/lexical [(9+)](https://github.com/facebook/lexical/pulls?q=is%3Apr+author%3Akimseongyu+)
- Stack 기반 구분자 매칭 알고리즘을 도입하여 Markdown 강조 구문 변환 오류 수정, **[v0.40.0](https://github.com/meta/lexical/releases/tag/v0.40.0) 주목할 변화 선정** [#8093](https://github.com/facebook/lexical/pull/8093)
- macOS Chrome에서 다중 포맷 텍스트를 한글로 변경 시 **입력한 첫 문자가 사라지는 IME 문제 해결** [#8121](https://github.com/facebook/lexical/pull/8121)
- 조합형 문자 입력 중 커서 이동 시 포맷이 따라오는 오류 수정 [#8148](https://github.com/facebook/lexical/pull/8148) 

### meta/stylex [(1+)](https://github.com/facebook/stylex/pulls?q=is%3Apr+author%3Akimseongyu+)
- 트랜스파일링 과정 중 **Babel Plugin의 AST 최적화를 개선**해 CSS 변수 단위 누락 문제 해결 [#1435](https://github.com/facebook/stylex/pull/1435)
- 코드 패턴을 분석하는 **ESLint Plugin의 AST 검증 로직을 개선**하여 중첩된 가상 선택자의 린트 오류 수정 [#2074](https://github.com/meta/stylex/pull/2074)

### GoogleChrome/lighthouse
- lighthouse cli에서 이슈를 재현하며 **TTFB가 측정되지 않는 원인을 Google PSI 환경 문제로 좁혀** 이슈 트래킹에 기여 [Issue](https://github.com/GoogleChrome/lighthouse/issues/16861)

## Awards
- **2위**, SW/AI Project Fair 창의작품경진대회
- **3위**, SW/AI Devday 코딩 경진대회

## Activities
- AI·SW 마에스트로 (과학기술정보통신부)
- SK AI Leader Academy (SK AX)
- KSW Square Winter Program (Purdue University(USA), 과학기술정보통신부)
- 학부생 인턴 (소프트웨어 분석 및 테스팅 연구실)

## Contact
- [ksk85628781@gmail.com](mailto:ksk85628781@gmail.com)
- [kskksk0925@naver.com](mailto:kskksk0925@naver.com)
