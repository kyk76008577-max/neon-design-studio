NEON DESIGN STUDIO · Phase 4

최종 사용자 PC에는 Node.js 등 별도 프로그램을 설치하지 않습니다.
사용자는 NEON_DESIGN_STUDIO_Phase4.html을 브라우저에서 열어 편집합니다.
AI는 인터넷상의 별도 HTTPS 서버가 OpenAI API를 중계하며 API 키는 서버에만 보관합니다.

이 패키지는 서버 배포 준비물이며, 서버가 실제 인터넷에 배포된 상태는 아닙니다.
AI 기능을 사용하려면 신뢰할 수 있는 호스팅 서비스에 server.js와 package.json을 배포해야 합니다.

Render 배포 예시:
1. server.js, package.json, render.yaml을 GitHub 저장소에 올립니다.
2. Render에서 New > Blueprint로 저장소를 연결합니다. 무료 플랜은 일정 시간 사용하지 않으면 잠들 수 있어 첫 접속 때 시작 지연이 생길 수 있습니다.
3. 서비스의 OPENAI_API_KEY 환경변수/Secret에 API 키를 입력합니다.
4. 배포 후 https://서비스주소.onrender.com/api/health 에서 상태를 확인합니다.
5. HTML의 'AI 서버 주소'에 https://서비스주소.onrender.com 을 입력하고 저장합니다.

보안 주의:
- API 키를 HTML이나 ZIP에 입력하지 마세요.
- ALLOWED_ORIGINS=*는 테스트용 설정입니다. 실제 운영 시 허용 도메인을 제한하세요.
- 현재 기본 IP별 요청 제한만 있습니다. 공개 운영 전에는 사용자 인증, 요청별 비용 한도, 로그 모니터링을 추가해야 합니다. 무료 플랜은 유휴 시 서비스가 잠들 수 있습니다.
- file:// 로 연 HTML은 브라우저가 Origin을 null로 보낼 수 있어 호스팅 정책에 따라 CORS 제한을 조정해야 할 수 있습니다.
- Node.js는 서버 운영에만 필요하며 최종 사용자 PC에는 설치하지 않습니다.


[추가 보안 설정]
Render 환경변수에 NEON_ACCESS_CODE를 반드시 등록해야 해. 영문 대소문자와 숫자를 섞은 24자 이상의 임의 접속 코드를 만들고, OpenAI API 키와 마찬가지로 GitHub에 올리지 마. HTML 프로그램의 AI 서버 접속 코드 칸에는 동일한 값을 입력해. 접속 코드를 다른 사람과 공유하지 마.
