---
title: N빵 정산 웹서비스 (Term Project)
date: 2026-11-17
description: 초급프로젝트 Term Project · 2인 팀
status: "완료"
period: "2026년 11월 ~ 12월"
tags: ["React", "TypeScript", "Firebase", "디자인 패턴", "팀 프로젝트"]
---

## 프로젝트 소개
여행이나 모임처럼 여러 번 나눠서 쓴 돈을 한 번에 정산하는 웹서비스입니다. 모임 하나를 이벤트로 만들고, 그 안에 차수(1차 점심, 2차 카페처럼 참여자가 다른 자리)와 지출을 기록하면, 누가 누구에게 얼마를 보내면 되는지 계산해 줍니다. 송금은 보내는 사람과 받는 사람이 각각 확인하는 2단계로 기록합니다.

- 기간: 2026년 11월 ~ 12월
- 팀: 2인 (심아영, 임민아)
- 배포 주소: http://s.jedutools.io:23233
- 저장소: https://github.com/ah0-say/term-project

## 주요 기능
- 이벤트 만들기와 초대 링크로 참여
- 차수별 참여자 지정, 지출 기록(균등분할, 직접입력)
- 정산 계산(사람별 상계, 송금 횟수 줄이기 중 선택)
- 개인별 화면에 보낼 돈과 받을 돈 표시
- 송금 2단계 확인(송금 완료, 받았어요), 모두 확인되면 완료 보관함으로 이동
- 지출은 삭제하지 않고 취소로 보존, 정산 시작 후에는 수정 불가

## 사용 기술
- React, TypeScript, Vite
- Firebase Authentication, Cloud Firestore, Firestore Security Rules
- Vitest, Firebase 에뮬레이터(Rules 테스트), GitHub Actions
- JCloud 배포

## 내 역할과 기여
팀원은 이벤트·멤버 기능, 화면 디자인, 배포를 주로 맡았고, 저는 아래를 맡았습니다.

- 정산 기능: 분할·정산 계산 도메인 함수, 로그인 초기 구현, 차수·지출 화면, 정산 시작과 송금 확인 화면, 정산 관련 Firestore Rules
- 디자인 패턴 10종 리팩터링: Singleton, Adapter, Repository, Strategy, Factory Method, State, Composite, Observer, Command, Facade. 패턴마다 이슈 1개, PR 1개로 나누고, 패턴 문서(docs/patterns/)와 테스트를 함께 작성했습니다.
- 테스트와 CI: GitHub Actions로 빌드, 단위 테스트, Rules 에뮬레이터 테스트를 PR마다 실행하도록 구성했습니다. Rules 테스트 65건을 작성했습니다(이후 팀 전체 77건).
- 배포 화면 점검과 수정: 배포된 화면을 점검해 개선 목록을 만들고, 그중 기능 문제(지출 0건일 때 정산이 바로 완료되는 문제, 지출 금액 상한 없음)를 고쳤습니다(이슈 #52, PR #53).
- 문서: README 최종 정리

## 결과
- 단위 테스트 184건, Rules 테스트 77건 통과(최종 커밋 기준)
- 작업은 모두 이슈 → 브랜치 → PR → CI 확인 → 병합 순서로 진행

## 실행 방법
```bash
git clone https://github.com/ah0-say/term-project.git
cd term-project
npm ci
npm run dev        # .env.local에 Firebase 설정 필요, README 참고
npm test           # 단위 테스트
npm run test:rules # Rules 테스트, Java 21 필요
```

## 배운 점
- 화면 하나에 몰려 있던 계산과 저장을 패턴으로 나누면서, 각 부분을 따로 테스트할 수 있다는 것이 가장 큰 장점이었습니다.
- Security Rules는 코드에 써도 배포해야 서버에 반영된다는 것을 정산 시작 오류를 겪으며 배웠습니다.
- AI(Claude Code)로 코드를 작성할 때도 커밋마다 빌드와 테스트를 통과시키고, 확인하지 못한 것을 PR에 따로 적어 직접 검증했습니다.
