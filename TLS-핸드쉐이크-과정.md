# TLS 핸드셰이크와 CA 인증서 전달 과정

TLS(Transport Layer Security)는 HTTPS의 핵심 보안 프로토콜로, 클라이언트(예: 브라우저)와 서버 간 안전한 연결을 설정합니다. 이 과정에서 **핸드셰이크(Handshake)**가 이루어지며, 특히 **CA 인증서** 전달과 검증이 중요한 역할을 합니다. 이 문서에서는 TLS 핸드셰이크 단계를 자세히 설명하고, 인증서가 어떻게 전달되는지 보여줍니다.

---

## TLS 핸드셰이크란?

TLS 핸드셰이크는 클라이언트와 서버가 연결을 시작할 때 서로를 인증하고 암호화 키를 교환하는 과정입니다. 이 과정에서:
- 서버는 자신의 신원을 증명하기 위해 **인증서(Certificate)**를 전달합니다.
- 클라이언트는 **인증 경로(Certificate Chain)**를 검증해 서버를 신뢰할지 결정합니다.

핸드셰이크는 몇 단계로 나뉘며, CA 인증서 전달은 그 중 핵심입니다. 아래에서 단계별로 살펴보겠습니다.

---

## TLS 핸드셰이크 단계와 인증서 전달

### 1. 클라이언트 헬로 (Client Hello)
- **누가 시작하나요?**: 클라이언트(예: 브라우저, Java 앱).
- **무엇을 보내요?**:
  - 지원하는 TLS 버전 (예: TLS 1.3).
  - 지원하는 암호화 알고리즘 (예: AES, RSA).
  - 랜덤 데이터 (보안용 nonce).
  - 서버 이름 (SNI, 예: `example.com`).
- **인증서와 관련 있나요?**: 아직 아님. 이 단계는 연결 준비 단계입니다.

```plaintext
클라이언트: "안녕, example.com! TLS 1.3과 AES로 연결하고 싶어."
2. 서버 헬로 (Server Hello)
누가 응답하나요?: 서버.
무엇을 보내요?:
선택한 TLS 버전과 암호화 알고리즘.
서버 측 랜덤 데이터.
인증서와 관련 있나요?: 아직 직접 전달은 안 하지만, 다음 단계로 이어질 준비를 합니다.
plaintext

접기

자동 줄바꿈

복사
서버: "좋아, TLS 1.3과 AES로 하자. 이제 내 인증서를 줄게."
3. Certificate 메시지 (인증서 전달)
핵심 단계: 여기서 서버가 인증서 체인을 클라이언트에 보냅니다.
무엇을 보내요?:
최종 엔터티 인증서: 서버의 도메인(예: example.com)을 위한 인증서.
중간 CA 인증서: 최종 인증서를 발급한 중간 CA의 인증서 (예: DigiCert SHA2 Secure Server CA).
루트 CA 인증서는 제외: 클라이언트가 신뢰 저장소에서 가져온다고 가정.
전달 방식: X.509 형식으로, PEM 또는 DER 인코딩으로 전송.
예시 인증서 체인
plaintext

접기

자동 줄바꿈

복사
Certificate chain:
  0: example.com (발급자: DigiCert SHA2 Secure Server CA)
  1: DigiCert SHA2 Secure Server CA (발급자: DigiCert Global Root CA)
참고: 루트 CA 인증서(DigiCert Global Root CA)는 보내지 않음.
plaintext

접기

자동 줄바꿈

복사
서버: "여기 내 신분증(example.com)과 중간 CA 인증서야. 루트 CA는 네가 이미 가지고 있지?"
4. 서버 키 교환 (Server Key Exchange, 선택적)
언제 필요해요?: TLS 1.2 이하에서 주로 사용. TLS 1.3에서는 통합됨.
무엇을 보내요?: 암호화 키 교환을 위한 추가 데이터.
인증서와 관련 있나요?: 직접적 연관은 없지만, 인증서의 공개 키가 키 교환에 사용될 수 있음.
5. 서버 헬로 완료 (Server Hello Done)
무엇을 하나요?: 서버가 "이제 다 보냈어, 너 차례야"라고 신호.
클라이언트는 받은 인증서를 검증하기 시작합니다.
6. 클라이언트의 인증서 검증
누가 하나요?: 클라이언트.
어떻게 하나요?:
서명 확인:
example.com 인증서가 중간 CA의 공개 키로 서명되었는지 확인.
중간 CA 인증서가 루트 CA의 공개 키로 서명되었는지 확인.
유효성 점검:
인증서 만료 여부.
도메인 이름 일치 여부 (예: example.com이 SAN에 포함).
폐지 여부 (CRL/OCSP, 선택적).
인증 경로 구축:
신뢰 저장소에서 루트 CA 인증서(예: DigiCert Global Root CA)를 찾아 경로 완성.
결과:
성공: "이 서버 믿을 만해!"
실패: 오류 발생 (예: SunCertPathBuilderException).
인증 경로 예시
plaintext

접기

자동 줄바꿈

복사
example.com → DigiCert SHA2 Secure Server CA → DigiCert Global Root CA
7. 키 교환 및 연결 완료
무엇을 하나요?:
클라이언트와 서버가 대칭 키(예: AES)를 생성하기 위해 비밀을 교환 (예: Diffie-Hellman).
핸드셰이크 완료 후 암호화 통신 시작.
인증서와 관련 있나요?: 인증서 검증이 끝난 후라 직접 연관은 없음.
plaintext

접기

자동 줄바꿈

복사
클라이언트: "인증서 확인했어. 이제 안전하게 대화 시작!"
인증서 전달과 검증의 핵심 포인트
누가 인증서를 주나요?: 서버가 Certificate 메시지로 전달.
무엇을 주나요?: 최종 엔터티 인증서 + 중간 CA 인증서.
루트 CA는 왜 안 주나요?: 클라이언트의 신뢰 저장소(예: Java cacerts)에 이미 있음.
클라이언트는 뭘 하나요?: 인증서 체인을 검증하고 루트 CA까지 경로를 확인.
오류가 발생하는 경우
TLS 핸드셰이크에서 인증서 관련 오류가 발생할 수 있습니다:

중간 CA 인증서 누락: 서버가 체인을 완전히 안 보내면 경로 구축 실패.
루트 CA 미등록: 신뢰 저장소에 루트 CA가 없으면 오류 (예: 자체 서명 인증서).
해결법:
서버 설정 점검.
클라이언트 신뢰 저장소에 인증서 추가.
예시 오류 (Java)
plaintext

접기

자동 줄바꿈

복사
sun.security.provider.certpath.SunCertPathBuilderException: unable to find valid certification path to requested target
확인 방법
서버가 어떤 인증서를 보내는지 확인하려면:

bash

접기

자동 줄바꿈

복사
openssl s_client -connect example.com:443 -showcerts
출력에서 인증서 체인 확인 가능.