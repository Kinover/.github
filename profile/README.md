<h1 align="center">
  <img src="https://avatars.githubusercontent.com/u/206313018?s=200&v=4" width="30" alt="Kinover Logo" />
  Kinover
</h1>

<p align="center">
  <b>Kinover는 가족만을 위한 비공개 SNS입니다.</b><br/>
  오늘 하루 어땠는지 길게 설명하지 않아도,<br/>
  이모지 하나와 사진 한 장으로 마음과 시간을 나눌 수 있는 가족 전용 공간입니다.
</p>

<p align="center">
  <sub>📦 서비스 종료 · 기록 보관용</sub>
</p>

<br/>

<p align="center">
  <img src="https://raw.githubusercontent.com/Kinover/kinover_frontend/main/docs/screenshots/banner.png" width="640" alt="Kinover" />
</p>

## 📱 Screenshots

<table>
  <tr>
    <td align="center"><img src="https://raw.githubusercontent.com/Kinover/kinover_frontend/main/docs/screenshots/01-home.png" width="160" alt="홈" /><br/><sub>홈</sub></td>
    <td align="center"><img src="https://raw.githubusercontent.com/Kinover/kinover_frontend/main/docs/screenshots/02-emotion.png" width="160" alt="기분 공유" /><br/><sub>기분 공유</sub></td>
    <td align="center"><img src="https://raw.githubusercontent.com/Kinover/kinover_frontend/main/docs/screenshots/03-calendar.png" width="160" alt="가족 일정" /><br/><sub>가족 일정</sub></td>
    <td align="center"><img src="https://raw.githubusercontent.com/Kinover/kinover_frontend/main/docs/screenshots/04-memory.png" width="160" alt="추억" /><br/><sub>추억</sub></td>
    <td align="center"><img src="https://raw.githubusercontent.com/Kinover/kinover_frontend/main/docs/screenshots/05-ai-kino.png" width="160" alt="AI 키노" /><br/><sub>AI 키노</sub></td>
  </tr>
</table>

<br/>

## 🗓️ Project Period
- 2025.03 ~ 2026.05
- 현재 서비스 종료, 저장소는 기록 보관용으로 공개 유지

## 🚀 Key Improvements (Recent Updates)
- **실시간 동기화 안정화**: WebSocket + Redis Pub/Sub 기반으로 채팅/접속 상태 동기화 개선
- **상태 관리 정리**: Redux Toolkit + redux-persist 구조로 전역 상태 관리 일관화
- **AI 인터랙션 도입**: OpenAI API 기반 대화 기능 연동
- **배포 자동화**: GitHub Actions + AWS 환경 연동으로 배포/운영 효율화
- **모바일 UX 개선**: 바텀시트 하단 safe-area, Android 실기기 터치/레이아웃 이슈 대응
- **전화번호 인증**: Firebase Phone Auth + 서버 idToken 검증으로 본인 확인 및 중복 번호 처리
- **다크 모드 지원**: 테마 토큰 도입 및 전역 UI·네이티브 설정 반영
- **감정 버블 UI**: 홈 화면 가족 멤버 탭 시 감정 이모지 버블 표시
- **가족 없이 홈 접근 허용**: 가족 미설정 상태에서도 홈 화면 진입 가능하도록 개선

<br/>

## 🛠️ Tech Stack

### Frontend
- **Framework**: React Native
- **State Management**: Redux Toolkit, RTK Query, Redux Persist
- **Navigation**: React Navigation
- **Network**: Axios, Native WebSocket
- **Storage/Security**: MMKV, Keychain
- **Auth**: Kakao Login, Apple Login, JWT
- **UI/Animation**: Reanimated, Lottie, Bottom Sheet (@gorhom/bottom-sheet)
- **Media**: FastImage, Image Picker, Video

### Realtime / Notification
- **Realtime**: WebSocket (native), Redis Pub/Sub (backend)
- **Push**: Firebase Messaging, Notifee
- **Network Recovery**: NetInfo 기반 재연결 처리

### Backend
- **Language/Runtime**: Java 17
- **Framework**: Spring Boot 3
- **Data Access**: Spring Data JPA, MariaDB
- **Security/Auth**: Spring Security, JWT (JJWT / java-jwt), OAuth2 Client/Resource/Authorization Server
- **Realtime**: Spring WebSocket, Redis Pub/Sub, Redisson
- **API Docs**: Swagger/OpenAPI (springdoc-openapi)
- **Mapping/Boilerplate**: MapStruct, Lombok
- **Config**: java-dotenv, `.env` 기반 환경변수 로딩

### Infra & DevOps
- **Cloud**: AWS (EC2, RDS, S3)
- **Web Server**: Nginx
- **HTTPS**: Certbot
- **CI/CD**: GitHub Actions (Gradle build → EC2 배포/재시작 자동화)

<br/>

## ✨ 주요 기능
- **실시간 소통**: 가족 채팅, 읽음 상태 반영, 접속 상태 확인
- **감정 공유**: 이모지 기반 오늘의 기분 공유 및 감정 버블 UI
- **공유 캘린더**: 가족 일정 등록/수정/조회
- **추억 저장소**: 사진/영상 업로드 및 아카이빙
- **AI 어시스턴트**: 가벼운 대화 및 생각 정리 보조
- **다크 모드**: 시스템 설정 연동 테마 지원

<br/>

## 👥 팀원 소개
| 이름 | 역할 | GitHub |
| :--- | :--- | :--- |
| 박지윤 | PM / 프론트엔드 개발 | [@zzizi6](https://github.com/zzizi6) |
| 정주원 | PM / 백엔드 개발 | [@ChungJuwon](https://github.com/ChungJuwon) |
| 유은재 | UX/UI 디자이너 | [@Jay-45-design](https://github.com/Jay-45-design) |

<br/>

## 📌 Repository
- [🔗 Kinover Frontend](https://github.com/Kinover/kinover_frontend)
- [🔗 Kinover Backend](https://github.com/Kinover/kinover_backend)
