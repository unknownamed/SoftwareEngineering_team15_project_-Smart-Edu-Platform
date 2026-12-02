# 사각사각

학생이 학습 일정을 세우고, 오늘 할 일을 칸반 보드에서 옮기고, 끝낸 내용을 다시 복습하는 웹·모바일 학습 관리 앱입니다. 노트·퀴즈·집중 기록을 같은 학습 흐름에 담았습니다.

예를 들어 글자가 작아 일정을 읽기 어려운 학생은 설정에서 글자 크기와 대비를 조정한 뒤 일정으로 돌아옵니다. 읽어주기나 음성 입력을 이용하고, 복습할 날짜까지 그 자리에서 정할 수 있습니다.

<a href="https://cdn.jsdelivr.net/gh/unknownamed/unknownamed@86bd8167728128003c5494812b090fdb25d82b1b/assets/sagaksagak-desktop-demo.mp4"><img src="docs/demo/walkthrough.gif" width="700" alt="실제 배포 시연 · 접근성 설정, 학습 일정, 칸반 상태 변경"></a>

[시연 영상 재생 · MP4](https://cdn.jsdelivr.net/gh/unknownamed/unknownamed@86bd8167728128003c5494812b090fdb25d82b1b/assets/sagaksagak-desktop-demo.mp4) · 실제 배포 시연 · 접근성 설정, 학습 일정, 칸반 상태 변경

[팀 발표 영상 · 접근성 시연부터](https://www.youtube.com/watch?v=_CGbutTUGhk&t=380s) · [서비스 체험](https://sagaksagak-smart-edu.vercel.app/)

## 어떤 점을 바꿨나요?

| 사용자가 하는 일 | 앱에서 달라지는 점 |
| --- | --- |
| 글자 크기나 고대비를 선택합니다. | 로그인한 뒤 다른 화면으로 이동해도 선택한 설정이 적용됩니다. |
| 글을 읽거나 입력합니다. | 본문 읽어주기와 음성 입력을 사용할 수 있습니다. |
| 다시 볼 일정을 고릅니다. | 일정 화면에서 바로 복습 알림을 등록합니다. |

[접근성 설정 화면](screenshots/accessibility-settings/20260603-020-accessibility-settings-screen.png) · [구현과 검토가 담긴 PR #209](https://github.com/jeongiryang/SoftwareEngineering_team15_project_-Smart-Edu-Platform/pull/209)

## 웹 화면을 로컬에서 열기

저장소 안에서 프론트엔드와 백엔드가 각각 패키지를 관리합니다. Node.js 24에서 아래 명령으로 웹 번들을 생성했습니다. 로그인과 데이터 저장에는 백엔드 설정이 필요합니다. 접근성·일정 개선은 황대겸이 맡았습니다.

```sh
cd src/frontend
npm ci
npm run expo:export:web
npm run web
```

[팀 원본 저장소](https://github.com/jeongiryang/SoftwareEngineering_team15_project_-Smart-Edu-Platform) · [기존 팀 README](https://github.com/unknownamed/SoftwareEngineering_team15_project_-Smart-Edu-Platform/blob/adf02fe48523f2abad368bc91b1e423a018a5cc6/README.md)
