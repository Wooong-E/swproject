# 경산시 관광 웹 서비스

경산의 관광지와 여행 콘텐츠를 둘러보고 자신만의 여행 코스를 계획할 수 있는 팀 프로젝트입니다.

## 주요 기능

- 관광지, 카페, 음식점 등 카테고리별 장소 조회
- 장소 상세 정보, 월간 매거진, 리뷰와 관심 장소
- 여행 조건 입력, 코스 생성과 저장한 코스 조회
- 회원가입, 로그인과 콘텐츠 신고

## 기술 및 구조

Java 17, Spring Boot, Spring Data JPA, Spring Security, QueryDSL, MySQL을 사용합니다. 화면은 Thymeleaf, HTML, CSS, JavaScript로 구성합니다.

- [서버 코드](src/main/java/com/example/swproject/) — 요청 처리, 서비스 로직, 데이터베이스 연동
- [화면 템플릿](src/main/resources/templates/) 및 [정적 리소스](src/main/resources/static/)

## 로컬 실행

JDK 17과 MySQL을 준비하고 로컬 DB를 생성합니다. 다음 명령의 예시 값을 자신의 로컬 설정에 맞춰 변경하세요.

```powershell
$env:SPRING_DATASOURCE_URL = 'jdbc:mysql://localhost:3306/testdb'
$env:SPRING_DATASOURCE_USERNAME = 'local_user'
$env:SPRING_DATASOURCE_PASSWORD = 'local_password'
.\gradlew.bat bootRun
```

macOS/Linux에서는 같은 환경변수를 설정한 후 `./gradlew bootRun`을 사용하세요. 기동 후 브라우저에서 `http://localhost:8080`을 엽니다. 일부 화면을 확인하려면 관광지 등의 예시 데이터가 필요합니다.
