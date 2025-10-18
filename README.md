# 📚 Booklog – 독서 기록 & 하이라이트 아카이브 앱

Booklog는 단순 독서 기록이 아닌,  
**책에서 얻은 인사이트(하이라이트, 메모, 감상)**를 저장하고 돌아보는 **개인 지식 아카이브 앱**입니다.

---

## 🎯 목표 기능
- 책 등록 (카카오 책 API 연동)
- 읽기 상태 관리 (읽고싶음 / 읽는중 / 완독)
- 하이라이트 & 메모 저장
- 캘린더 / 통계 기반 독서 관리
- 사용자 계정 (JWT 로그인)

---

## 🛠 기술 스택 (백엔드 기준)
| Layer   | Tech |
|---------|------|
| Backend | Spring Boot / Gradle / JPA |
| DB      | MySQL (Docker) |
| Cache   | Redis (예정) |
| Auth    | JWT (로그인 예정) |
| Deploy  | Docker, Jenkins, AWS (계획) |

---

## 📌 프로젝트 구조 (Monorepo 예정)
booklog/
├─ backend/ # Spring Boot API
├─ frontend/ # React (Web)
├─ android/ # Android (WebView)
└─ README.md
└─ docker-compose.yml
