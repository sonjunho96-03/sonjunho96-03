<img src="./assets/junho.svg" width="100%" alt="Junho Son · Embedded Systems / On-device AI">

**안녕하세요, 손준호입니다.** STM32로 센서와 모터를 제어하고, Python으로 장비 상태를 확인하는 화면을 만듭니다.

“마지막 한 대를 두 사람이 동시에 빌리면 어떻게 될까?”처럼 실제 사용 중에 생길 수 있는 문제를 찾아봅니다. TwinSight에서는 [두 번째 요청이 재고 확인 단계에서 멈추는 과정](https://github.com/sonjunho96-03/TwinSight/blob/main/docs/engineering.md#L19-L25)을 기록했습니다.

## 주요 프로젝트

### <img src="./assets/vision.svg" width="26" height="26" align="top" alt="">  [TwinSight](https://github.com/sonjunho96-03/TwinSight) · 실습 장비 대여·반납

카메라로 장비를 인식해 **누가 무엇을 빌렸고 언제까지 반납해야 하는지** 기록하는 시스템을 제안했습니다.
로고와 웹 화면을 디자인하고, 회원가입·로그인과 반납 기한 관리를 구현했습니다. 팀원과 함께 SQLite 대여 기록에 회원 정보와 반납 예정일을 연결했습니다.

[시연 영상 · 1분 25초](https://github.com/sonjunho96-03/TwinSight/blob/main/docs/media/twinsight-demo.mp4)　·　[대여 확정 코드](https://github.com/sonjunho96-03/TwinSight/blob/main/app/v3.py#L279-L301)　·　[사진 91장 검증 결과](https://github.com/sonjunho96-03/TwinSight/blob/main/docs/validation.md)

### <img src="./assets/control.svg" width="26" height="26" align="top" alt="">  [Smart Factory](https://github.com/Lucas-SJeong/edge-ai-smart-factory) · AI 비전 검사와 자동 분류

작업자 조작반과 분류 장치를 제어하는 **STM32 두 대의 펌웨어**를 작성했습니다.
조작반은 중앙 제어기의 해제 응답을 받아야 비상 정지가 풀리도록 했고, 분류 장치는 검사 결과에 따라 PWM으로 서보 모터의 각도를 바꾸도록 했습니다.

[비상 정지 해제 조건](https://github.com/Lucas-SJeong/edge-ai-smart-factory/blob/main/stm_board/assembly_hmi_stm32_1/Core/Src/hmi_main_final.c#L803-L818)　·　[서보 제어 코드](https://github.com/Lucas-SJeong/edge-ai-smart-factory/blob/main/stm_board/assembly_motion_stm32_2/Core/Src/motion_main_final.c#L576-L604)　·　[통합 PR](https://github.com/Lucas-SJeong/edge-ai-smart-factory/pull/2)

### <img src="./assets/signal.svg" width="26" height="26" align="top" alt="">  [회전체 상태 모니터링](https://github.com/wooseokkim1992-byte/firmware_project) · 진동 감지와 모터 정지

MPU6050의 3축 가속도에서 중력과 오프셋을 제거하고, 진동의 실효값(RMS)과 최댓값(Peak)을 계산했습니다.
**정상·주의·위험**을 구분하는 로직을 구현하고, 위험 상태에서 릴레이가 모터를 정지시키는지 팀원들과 확인했습니다.

[진동 신호 처리](https://github.com/wooseokkim1992-byte/firmware_project/blob/main/control-stm32/MyApp/hw/sjh_driver/vibration.c#L416-L448)　·　[상태 판정 코드](https://github.com/wooseokkim1992-byte/firmware_project/blob/main/control-stm32/MyApp/hw/sjh_driver/vibration_state.c#L210-L310)　·　[센서 구현 PR](https://github.com/wooseokkim1992-byte/firmware_project/pull/2)

### <img src="./assets/quiz.svg" width="26" height="26" align="top" alt="">  [Movie Poster Quiz](https://github.com/ruruo1385/mini_proj_one) · 영화 포스터 퀴즈

포스터의 일부를 보고 영화 제목을 맞히는 **PySide6** 게임입니다.
난이도에 따라 포스터를 나누는 방식과 문항별 30초 타이머를 구현하고, 첫 조각에 영화 제목이 노출될 가능성을 줄였습니다.

[난이도 설정](https://github.com/ruruo1385/mini_proj_one/blob/main/movie_quiz/features/difficulty.py)　·　[문항 타이머](https://github.com/ruruo1385/mini_proj_one/blob/main/movie_quiz/features/question_timer.py)　·　[기능 통합 PR](https://github.com/ruruo1385/mini_proj_one/pull/3)

## 학습 기록

**온디바이스 AI SW 개발 과정**　2026년 7월 시작 · 2027년 2월 수료 예정

[C · 엔디언과 CLI 구현](https://github.com/sonjunho96-03/C_basic)　·　[Python · 코딩 연습](https://github.com/sonjunho96-03/coding_practice)
