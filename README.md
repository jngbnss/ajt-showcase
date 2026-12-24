# AJT

SSAFY 팀 프로젝트 · 문종빈의 백엔드 기여와 기술 경험

**한국어** · [English](./README.en.md)

<table>
<tr><td width="10000">
<p><img src="https://img.shields.io/badge/AI%20KNOWLEDGE%20PLATFORM-2763B4?style=for-the-badge" alt="AI KNOWLEDGE PLATFORM" /></p>
<h3>📚 AJT — AI 기반 사내 지식·일정 플랫폼</h3>
<p><a href="./assets/ajt.png"><img src="./assets/ajt.png" alt="실제 서비스 화면 · 위키 관리" width="860" /></a><br/><sub>실제 서비스 화면 · 위키 관리</sub></p>
<p>사내 문서를 AI로 위키화하고, 사용자 권한에 맞춰 지식과 일정을 조회하는 서비스입니다.</p>
<p><img src="https://img.shields.io/badge/Java-ED8B00?style=flat-square&amp;logo=openjdk&amp;logoColor=white" alt="Java" />
<img src="https://img.shields.io/badge/Spring%20Boot-6DB33F?style=flat-square&amp;logo=springboot&amp;logoColor=white" alt="Spring Boot" />
<img src="https://img.shields.io/badge/Spring%20Security-6DB33F?style=flat-square&amp;logo=springsecurity&amp;logoColor=white" alt="Spring Security" />
<img src="https://img.shields.io/badge/JPA-59666C?style=flat-square&amp;logo=hibernate&amp;logoColor=white" alt="JPA" />
<img src="https://img.shields.io/badge/MySQL-4479A1?style=flat-square&amp;logo=mysql&amp;logoColor=white" alt="MySQL" /></p>
<p><strong>집중한 문제 · 인증 이후에도 유지되는 권한과 수정 충돌 처리</strong></p>
<ul>
<li><strong>담당 작업:</strong> 인증·비밀번호 관리, 사용자·부서 관리, 일정·문의 기능 개발</li>
<li><strong>개선 경험:</strong> 문서·위키 접근 제어, 일정·문의 충돌 처리, 기존 JWT의 계정 상태·권한 재검증</li>
</ul>
<p><a href="https://lab.ssafy.com/s15-webmobile2-sub1/S15P11B106"><img src="https://img.shields.io/badge/SOURCE%20CODE-2763B4?style=flat-square&amp;logo=gitlab&amp;logoColor=white" alt="SOURCE CODE" /></a> <a href="https://www.youtube.com/watch?v=fk7IhHb2eV8"><img src="https://img.shields.io/badge/DEMO-2763B4?style=flat-square&amp;logo=youtube&amp;logoColor=white" alt="DEMO" /></a></p>
</td></tr>
</table>

## 인증과 권한 관리

인증·비밀번호 관리, 사용자·부서 관리와 문서·위키 접근 제어를 담당했습니다. 토큰 발급 이후 계정의 상태나 권한이 바뀌는 상황도 요청 처리에 반영하도록 보완했습니다.

- 기존 JWT를 가진 계정의 비활성·미승인 상태 재검증
- 관리자 권한 변경을 반영하는 접근 제어 보완
- 사용자·부서와 문서·위키 공개 범위를 연결하는 조회 처리

## 일정·문의의 수정 충돌 처리

여러 사용자가 같은 데이터를 수정할 때 오래된 화면의 저장이 최신 내용을 덮어쓰지 않도록 버전 기반 충돌 처리를 보완했습니다. 현재 버전의 저장과 오래된 버전의 충돌 응답 경로를 테스트로 확인한 기록이 있습니다.

실제 병렬 부하 전체의 무결성을 입증했다는 의미로 확대하지 않습니다.

## 일정 관리 화면

![AJT 일정 관리 화면](./assets/ajt-schedule.png)

[서비스 시연 영상](https://www.youtube.com/watch?v=fk7IhHb2eV8)


---

이 저장소는 화면과 개인 기여를 정리한 공개 소개 자료입니다. 팀 전체 기능과 개인 담당 범위를 구분해 기재했습니다. 원본 소스 링크는 접근 권한이 필요할 수 있습니다.

[GitHub Profile](https://github.com/jngbnss)
