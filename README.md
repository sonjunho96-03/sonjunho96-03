<img src="./assets/junho.svg" width="100%" alt="Junho Son · Embedded Systems / On-device AI">

**안녕하세요, 손준호입니다.** STM32 기반 펌웨어와 온디바이스 AI를 공부하고 있습니다.<br>
C로 센서 신호를 처리하고 모터를 제어합니다. Python으로는 장비 상태를 보여 주는 GUI와 웹 대시보드를 만듭니다.

온디바이스 AI SW 개발 1기 · 2026년 7월 시작 · 2027년 2월 수료 예정

## Tech Stack

| 분야 | 기술 및 도구 |
| :--- | :--- |
| **언어** | `C` `Python` `JavaScript` `SQL` |
| **임베디드** | `STM32F411RE` `STM32 HAL` `STM32CubeMX` `STM32CubeIDE` |
| **주변장치 · 인터페이스** | `GPIO` `EXTI` `ADC` `DMA` `TIM` `PWM` `I2C` `UART` |
| **통신** | `Bluetooth` `Wi-Fi` `TCP/IP` `소켓 프로그래밍` `MQTT` |
| **보드 · 컴퓨터 비전** | `Raspberry Pi` `TOPST D3-G` `TOPST AI-G` `OpenCV` `YOLOv8` |
| **GUI · 웹 · DB** | `PySide6` `HTML` `CSS` `SQLite` |
| **개발 환경** | `Linux` `Git` `GitHub` `CMake` `PyInstaller` |

## 주요 프로젝트와 담당 업무

### <img src="./assets/vision.svg" width="26" height="26" align="top" alt="">  [TwinSight](https://github.com/sonjunho96-03/TwinSight) · AI 기반 실습 장비 대여·반납 시스템

Raspberry Pi 5 두 대가 각각 `YOLOv8n`으로 장비 10종을 구분합니다. TOPST D3-G가 `MQTT`로 받은 사진을 AI-G에 보내면 `YOLOv8s`로 수량을 다시 확인합니다.

- **기획·디자인**　카메라 기반 장비 대여 방식 제안, 팀 로고와 대시보드 디자인
- **웹 개발**　`Python`과 `JavaScript`로 회원가입·로그인, 검수 목록, 대여 확정 및 반납 화면 구현
- **DB 공동 구현**　`SQLite` 대여·반납 기록에 회원 정보와 반납 예정일을 연결하고 관리자 화면에서 사용자별 미반납 수량과 연체 일수를 조회하도록 구현

[시연 영상 보기 · 1분 25초](https://github.com/sonjunho96-03/TwinSight/blob/main/docs/media/twinsight-demo.mp4)

---

### <img src="./assets/control.svg" width="26" height="26" align="top" alt="">  [Smart Factory](https://github.com/Lucas-SJeong/edge-ai-smart-factory) · AI 비전 품질 검사 및 자동 분류

Jetson Nano의 검사 결과에 따라 서보 모터가 제품을 분류합니다. 작업자 조작반과 분류 장치에 들어가는 **STM32F411RE 두 대의 펌웨어**를 맡았습니다.

- **펌웨어 설정**　`STM32CubeMX`로 핀과 주변장치를 설정하고 `C`와 `STM32 HAL`로 두 보드의 제어 로직 구현
- **조작반**　`HC-06` Bluetooth UART 수신 링 버퍼, `EXTI` 비상 정지 입력, `ADC` 수동 조작 및 `I2C` LCD 출력 구현
- **분류 장치**　`ESP-01`의 Wi-Fi TCP 수신 데이터에서 분류 명령을 추출하고 `TIM4`의 50 Hz PWM으로 `SG90` 서보 모터 각도 제어
- **통합 시험**　Raspberry Pi 4의 C 소켓 기반 제어 노드 `T8_CTRL`과 `T8_HMI`·`T8_MOTION`을 연결해 분류 동작과 비상 정지 해제 절차 확인

---

### <img src="./assets/signal.svg" width="26" height="26" align="top" alt="">  [회전체 상태 모니터링](https://github.com/wooseokkim1992-byte/firmware_project) · 진동 분석과 모터 정지

제어용 STM32가 진동과 소음(`ADC`·`DMA`)을 측정하고, Bluetooth로 관제용 STM32에 상태를 보냅니다. **진동 센서 드라이버와 상태 판정**을 담당했습니다.

- **센서 제어**　`I2C`로 `MPU6050`의 3축 가속도를 읽고 장착 각도에 따른 중력 성분과 오프셋 보정
- **신호 처리**　축별 노이즈를 필터링한 뒤 3축 신호를 합성해 진동의 실효값(`RMS`)과 최댓값(`Peak`) 계산
- **상태 판정**　진동 임계값에 따라 정상·주의·위험을 구분하는 상태 머신 구현. 히스테리시스와 연속 판정 횟수로 전환 조건 조정
- **통합 시험**　진동 판정 모듈을 릴레이 제어 모듈과 연결해 위험 상태에서 모터가 멈추는지 확인

---

### <img src="./assets/quiz.svg" width="26" height="26" align="top" alt="">  [Movie Poster Quiz](https://github.com/ruruo1385/mini_proj_one) · PySide6 기반 영화 퀴즈

포스터 일부를 보고 여섯 개의 보기에서 영화 제목을 맞히는 `Python` 게임입니다. `PySide6`로 화면을 구성하고 `PyInstaller`로 Windows 실행 파일을 만들었습니다.

- **UI·난이도**　난이도 선택 화면과 단계별 포스터 분할 구현 (`4×5` · `7×8` · `10×12`)
- **시간 제어**　포스터 로딩이 끝난 뒤 `QTimer`를 시작해 문항별 30초 제한시간과 시간 초과 처리
- **이미지 처리**　첫 조각에서 정답이 드러날 가능성을 줄이기 위해 제목 예상 영역을 피하는 로직 구현
