# 문제 해결: sun.security.provider.certpath.SunCertPathBuilderException: unable to find valid certification path to requested target 오류

## 📌 개요
- **발생 환경**: JDK 21, Spring Boot 3.0, Linux, aws 배포 환경
- **발생 빈도**: 항상 발생

## ❗ 문제 설명
문제가 발생한 상황을 상세히 기술합니다.
- 증상:
    - 아래의 에러 메세지와 함께 api 요청이 실패합니다.

- 로그 및 에러 메시지:
  ```plaintext
    sun.security.provider.certpath.SunCertPathBuilderException: unable to find valid certification path to requested target
  ```
- 재현 방법:
    한국 수출입 은행 환율 api에 https 요청

## 🔍 원인 분석
문제의 원인을 파악하는 과정과 분석 내용을 정리합니다.
- **분석 과정**:
  - 발생 err 검색

- **근본 원인**:
  - Java에서 HTTPS 연결을 설정할 때, SunCertPathBuilder는 서버가 제공한 인증서를 검증합니다. 이때 인증서를 검증하는 과정에서 문제가 발생하면 해당 err를 발생시킵니다.
 
    이 과정은 다음과 같습니다:

    1. 서버 인증서 수신: 클라이언트(여기서는 Java 애플리케이션)가 서버에 연결하면 연결과정에서 서버는 자신의 SSL 인증서와 이를 서명한 중간 CA 인증서를 보냅니다.
    
    2. 인증 경로 구축: Java는 이 인증서를 신뢰할 수 있는지 확인하기 위해 "인증 경로(Certificate Path)"를 구축합니다. 이는 서버 인증서 → 중간 CA 인증서 → 루트 CA 인증서로 이어지는 체인입니다.

    3. 인증 경로의 구축은 서버로 부터 받은 서버 인증서와 중간 CA 인증서를 기반으로 서버 인증서가 중간 CA로 부터 인증 되었는지, 중간 CA는 루트 CA로 부터 인증 되었는지를 판단합니다.이때 루트 CA가 클라이언트의 신뢰 저장소에 있다면 성공입니다.
    
    4. 신뢰 저장소 확인: Java는 기본적으로 $JAVA_HOME/lib/security/cacerts 파일(신뢰 저장소, Truststore)에 저장된 루트 CA 인증서를 기준으로 신뢰 여부를 판단합니다.
    
    5. 이 과정에서 문제가 생기면 SunCertPathBuilderException이 발생합니다.

### 해결법 1: (방법 요약)
- Http 요청으로 변경

- 장점: 간단하게 url만을 변경하면 됩니다.
- 단점: HTTP는 데이터를 암호화하지 않으므로, 네트워크 상에서 데이터가 노출될 위험이 있습니다. 민감한 정보를 다룬다면 HTTPS를 사용하는 것이 필수입니다.

### 해결법 2: (방법 요약)
- SSL 설정을 비활성화 합니다.
- 코드 변경 예시:
  ```java
    import javax.net.ssl.*;
    import java.security.SecureRandom;
    import java.security.cert.X509Certificate;

    public class SSLBypass {
        public static void disableSSLVerification() throws Exception {
            TrustManager[] trustAllCerts = new TrustManager[]{
                new X509TrustManager() {
                    public X509Certificate[] getAcceptedIssuers() { return null; }
                    public void checkClientTrusted(X509Certificate[] certs, String authType) {}
                    public void checkServerTrusted(X509Certificate[] certs, String authType) {}
                }
            };

            SSLContext sc = SSLContext.getInstance("SSL");
            sc.init(null, trustAllCerts, new SecureRandom());
            HttpsURLConnection.setDefaultSSLSocketFactory(sc.getSocketFactory());

            HostnameVerifier allHostsValid = (hostname, session) -> true;
            HttpsURLConnection.setDefaultHostnameVerifier(allHostsValid);
        }
    }
  ```
  `main` 시작시에 `disableSSLVerification()`을 호출합니다.
- 장점: 위의 코드만을 삽입한다면 다른 추가적인 설정 없이도 문제를 해결할 수 있습니다.
- 단점: 보안 위험이 있습니다.

### 해결법 3: (방법 요약)
- JAVA TrustStore에 인증서 추가

- 장점: 가장 정석적인 방법, 해당 서버를 신뢰하도록 CA를 등록해 놓습니다. 
- 단점: 따로 인증서를 발급 받은 후 서버에 등록해야 합니다. 인증서를 따로 관리해야하고 귀찮다.

### 최종 선택한 해결법
- 선택한 해결법: (예: 해결법 1)
- 선택 이유:
  - (예: 최소한의 변경으로 효과적인 문제 해결 가능)
  - (예: 추가적인 성능 저하 없이 해결 가능)
  - (예: 장기적인 유지보수 측면에서도 유리함)
  
## 🚀 추가 개선 사항
이 문제를 해결한 이후, 추가적으로 고려할 수 있는 개선 사항을 정리합니다.
- (예: 모니터링 시스템에 해당 에러 발생 시 알림 추가)
- (예: 캐시 만료 정책을 조정하여 데이터 유지 시간 최적화)
- (예: 향후 유사한 문제를 방지하기 위한 코드 리팩토링)

## 📚 참고 자료
- (관련 문서, 공식 문서, Stack Overflow 링크 등)
