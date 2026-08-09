# suhyunji.com

GitHub Pages 사용자 사이트 — `suhyunji.com`의 배포 몸.

## 경로

| 경로                   | 내용                                  | 정본(SSoT)                                   |
| ---------------------- | ------------------------------------- | -------------------------------------------- |
| `/`                    | 루트 자리표시                         | 이 리포                                      |
| `/message/`            | Message — Compliant Bulk Texting (EN) | `Keryx` 리포 `docs/site/message/`            |
| `/message/privacy/`    | Privacy Policy (EN)                   | `Keryx` 리포 `docs/site/message/privacy/`    |
| `/message/ko/`         | Message — 단체문자 준법 발송 · 지원   | `Keryx` 리포 `docs/site/message/ko/`         |
| `/message/ko/privacy/` | 개인정보 처리방침                     | `Keryx` 리포 `docs/site/message/ko/privacy/` |

언어의 결: EN이 기본(x-default). 시스템 언어가 한국어면 첫 방문에 JS가
`/message/ko/`로 안내하고, 수동 전환(localStorage `lang`)이 그것을 이긴다.

## 법

- **앱 페이지의 정본은 각 앱 리포의 `docs/site/`다.** 여기서 직접 고치지
  않는다 — 정본을 고쳐 복사해 온다(생성물을 고치면 다음 복사가 덮는다).
- 커스텀 도메인: `suhyunji.com` (apex). DNS는 Squarespace Domains에서
  GitHub Pages A 레코드 4개를 가리킨다. **MX(Google 메일)는 불가침.**
