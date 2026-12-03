# 사각사각

학생이 학습 일정을 세우고, 오늘 할 일을 칸반 보드에서 옮기고, 끝낸 내용을 다시 복습하는 웹·모바일 학습 관리 앱입니다. 노트·퀴즈·집중 기록을 같은 학습 흐름에 담았습니다.

예를 들어 글자가 작아 일정을 읽기 어려운 학생은 설정에서 글자 크기와 대비를 조정한 뒤 일정으로 돌아옵니다. 읽어주기나 음성 입력을 이용하고, 복습할 날짜까지 그 자리에서 정할 수 있습니다.

<img src="docs/demo/walkthrough.gif" width="700" alt="실제 배포 시연 · 접근성 설정, 학습 일정, 칸반 상태 변경">

[시연 영상 재생 · MP4](https://cdn.jsdelivr.net/gh/unknownamed/unknownamed@86bd8167728128003c5494812b090fdb25d82b1b/assets/sagaksagak-desktop-demo.mp4) · 실제 배포 시연 · 접근성 설정, 학습 일정, 칸반 상태 변경

[팀 발표 영상 · 접근성 시연부터](https://www.youtube.com/watch?v=_CGbutTUGhk&t=380s) · [서비스 체험](https://sagaksagak-smart-edu.vercel.app/)

## 학생의 하루로 보는 사각사각

| 학생이 하려는 일 | 앱에서 할 수 있는 일 |
| --- | --- |
| 오늘 할 공부 정하기 | 일정에 시험과 복습 날짜를 적고, 과제 보드에서 할 일과 진행 중인 일을 구분합니다. |
| 한 과목에 집중하기 | 집중 타이머를 켜고 학습 시간을 관리합니다. 학습 통계 화면에서는 활동 기록을 돌아봅니다. |
| 공부한 내용을 다시 꺼내기 | 노트와 퀴즈로 복습하고 AI 학습 화면에서 학습 도구를 엽니다. |
| 친구와 목표 공유하기 | 협동 퀘스트와 보스 레이드는 친구와 함께 참여하는 별도 학습 활동입니다. |

위 영상에서는 접근성 설정, 일정, 과제 보드의 실제 화면을 볼 수 있습니다. 로컬 PostgreSQL에서 시연용 학생을 가입시키고 로그인한 뒤, 새 과제를 등록해 ‘할 일 → 진행 중 → 완료’로 옮겼습니다. 다시 조회해 완료 상태가 유지되는지 확인했습니다. 백엔드 테스트 548개와 DB 연결 테스트도 통과했습니다. 협동 활동과 AI 응답은 이 시연에 포함되지 않습니다. [일정](src/frontend/src/screens/ScheduleScreen.js) · [과제 보드](src/frontend/src/screens/TaskBoardScreen.js) · [집중 타이머](src/frontend/src/screens/FocusTimerScreen.js) · [협동 퀘스트](src/frontend/src/screens/CollaborativeQuestScreen.js)

<img src="docs/demo/student-kanban.png" width="760" alt="시연 학생의 칸반 보드. 할 일 0건, 진행 중 0건, 완료 1건">

**시연 학생의 칸반.** 새 계정으로 로그인해 [학습 대시보드](docs/demo/student-home.png)에서 ‘칸반 열기’를 눌렀습니다. 앞서 완료한 과제 한 건이 오른쪽 완료 열의 집계에 남아 있습니다.

## 황대겸이 맡은 접근성과 복습 알림

| 사용자가 하는 일 | 앱에서 달라지는 점 |
| --- | --- |
| 글자 크기나 고대비를 선택합니다. | 로그인한 뒤 다른 화면으로 이동해도 선택한 설정이 적용됩니다. |
| 글을 읽거나 입력합니다. | 본문 읽어주기와 음성 입력을 사용할 수 있습니다. |
| 다시 볼 일정을 고릅니다. | 일정 화면에서 바로 복습 알림을 등록합니다. |

[접근성 설정 화면](screenshots/accessibility-settings/20260603-020-accessibility-settings-screen.png) · [구현과 검토가 담긴 PR #209](https://github.com/jeongiryang/SoftwareEngineering_team15_project_-Smart-Edu-Platform/pull/209)

## 한 학생이 글자를 키우고 다음 복습을 예약하기까지

학생이 오늘 할 일을 칸반 보드에서 확인하고 학습 자료를 연다고 해보겠습니다. 설정 화면에서만 글씨가 커지면 정작 읽어야 할 본문에서는 같은 불편이 반복됩니다. 그래서 접근성 화면이 값을 바꾸고, 공통 설정이 화면 사이에 선택을 전달하며, 서버는 로그인한 학생의 선호를 저장하는 구조로 연결했습니다.

저장 규격을 보여주는 테스트에서는 **글자 배율 1.4, 고대비 켜짐, 초등학생 친화 UI 켜짐, 알림 시각 20:30**을 한 요청으로 보냅니다. 응답에 네 값이 그대로 돌아오는지를 확인합니다. 별도 사례에서는 처음 방문한 학생의 기본값, 글자 배율 2.0 허용, 범위를 벗어난 배율의 거절을 각각 확인합니다. [화면 공통 설정](src/frontend/src/contexts/AccessibilityContext.js) · [설정 API와 테스트 입력](src/backend/tests/accessibility.test.js)

복습에서는 **평소 알림을 받을 시각**과 **다시 볼 일정 한 건**을 구분합니다. 기본 알림 시각을 저장한 뒤에도 학생은 일정 화면에서 특정 학습을 다시 볼 알림을 만들 수 있습니다. 위 시연에서 확인할 장면은 고대비 적용과 일정 이동이고, 저장값의 경계와 사용자별 알림 조회는 API 테스트에서 확인할 수 있습니다.

## 웹 화면을 로컬에서 열기

저장소 안에서 프론트엔드와 백엔드가 각각 패키지를 관리합니다. Node.js 24에서 아래 명령으로 웹 번들을 생성했습니다. 로그인과 데이터 저장에는 백엔드 설정이 필요합니다. 접근성·일정 개선은 황대겸이 맡았습니다.

```sh
cd src/frontend
npm ci
npm run expo:export:web
npm run web
```

[팀 원본 저장소](https://github.com/jeongiryang/SoftwareEngineering_team15_project_-Smart-Edu-Platform) · [기존 팀 README](https://github.com/unknownamed/SoftwareEngineering_team15_project_-Smart-Edu-Platform/blob/adf02fe48523f2abad368bc91b1e423a018a5cc6/README.md)
