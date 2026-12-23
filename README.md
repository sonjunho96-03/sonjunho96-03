<img src="./assets/junho.svg" width="100%" alt="Junho Son · Embedded Systems / On-device AI">

**안녕하세요, 손준호입니다.**

STM32 기반 **임베디드 소프트웨어**를 개발하고 실제 장비에서 동작을 검증합니다.<br>
제품 자동 분류기에서는 트레이 제어와 비상정지를, 팬 진동 감시 장치에서는 센서 신호 처리와 이상 판정을 맡았습니다.

**대한상공회의소 서울기술교육센터** · 온디바이스 AI SW 개발과정 1기<br>
2026년 7월 ~ 2027년 2월 (수료 예정)

## MASILO · 실외와 실내를 잇는 로봇 배송 시스템 (진행 중)

매장에서 건물까지는 실외 로봇이, 건물 안에서는 실내 로봇이 배송을 맡습니다. 실내 로봇이 다른 주문을 처리 중이어도 실외 로봇이 다음 배송에 나설 수 있도록 **보관함의 입고와 출고 시점을 분리했습니다.**

- **담당**　보관함 하드웨어 설계와 제어 펌웨어 개발을 맡았습니다. 보관함이 비어 있을 때는 입고만, 물품을 보관 중일 때는 출고만 허용하는 상태 머신(FSM)을 구현했습니다.
- **검증**　웹 버튼으로 로봇 도착을 모사하고 보드의 내장 LED로 상태 전환을 확인했습니다. 중복 명령, 입출고 순서 오류, 통신 끊김과 복구 등을 다룬 PC 모의 시험 21건을 모두 통과했습니다.
- **다음 단계**　보관함 카메라로 배송 로봇 2종을 구분하고, 인식 결과를 서버에 전송한 뒤 서보모터로 문을 여닫는 동작까지 연동할 계획입니다.

## Tech Stack

| 분야 | 기술 및 도구 |
| :--- | :--- |
| **언어** | `C` `C++` `Python` `JavaScript` `SQL` |
| **임베디드** | `STM32 (Cortex-M4)` `STM32 HAL` `STM32CubeMX` `STM32CubeIDE` |
| **주변장치 · 인터페이스** | `GPIO` `EXTI` `ADC` `DMA` `TIM` `PWM` `I²C` `UART` |
| **통신** | `Bluetooth` `Wi-Fi` `TCP/IP` `소켓 프로그래밍` `MQTT` |
| **보드 · 컴퓨터 비전** | `Arduino` `Raspberry Pi` `TOPST` `OpenCV` `YOLOv8` |
| **GUI · 웹 · DB** | `Qt 6` `Qt Charts` `PySide6` `HTML` `CSS` `SQLite` |
| **개발 환경** | `Linux` `Git` `GitHub` `CMake` `PyInstaller` |

**C++ · Qt 6 실습**　`Qt Charts`로 시간에 따른 조도·온도·습도 변화를 선 그래프로 표시했습니다.

## 주요 프로젝트와 담당 업무

### <img src="./assets/control.svg" width="26" height="26" align="top" alt="">  [IoT Vision](https://github.com/Lucas-SJeong/edge-ai-smart-factory) · 스마트 팩토리 비전 검사 및 자동 분류

Jetson Nano의 검사 결과에 따라 제품을 분류하는 시스템입니다. **조작반과 분류 트레이용 STM32 두 대의 펌웨어**를 개발하고 Raspberry Pi의 중앙 제어기와 연동했습니다.

- **조작반**　`STM32 HAL`로 `EXTI` 비상정지 입력, `ADC` 수동 조작, `I²C` LCD 출력을 구현했습니다. Bluetooth로 들어온 명령은 UART 수신 링 버퍼에 저장해 처리했습니다.
- **분류 장치**　`ESP-01`의 TCP 수신 데이터에서 분류 명령을 추출하고, `TIM4`의 50 Hz PWM으로 `SG90` 서보모터 각도를 제어했습니다.
- **비상정지**　분류 트레이를 1초간 기울여 두는 동안에도 명령을 읽도록 `HAL_GetTick()`으로 경과 시간을 계산했습니다. 비상정지 버튼을 눌렀을 때 복귀 시간이 지나도 트레이가 그 위치를 유지하는 것을 확인했습니다.

---

### <img src="./assets/signal.svg" width="26" height="26" align="top" alt="">  [VibGuard](https://github.com/wooseokkim1992-byte/firmware_project) · 회전체 진동 분석과 모터 정지

팬의 진동과 소음을 측정하고 위험 상태에서 모터를 정지시키는 시스템입니다. **3축 가속도 센서 드라이버와 진동 상태 판정**을 맡았습니다.

- **신호 처리**　`I²C`로 `MPU6050`의 3축 가속도를 읽고 중력 성분과 오프셋을 보정했습니다. 축별 노이즈를 필터링한 뒤 진동의 실효값(`RMS`)과 최댓값(`Peak`)을 계산했습니다.
- **상태 판정**　RMS로 정상·경고·위험을 판정하는 상태 머신을 구현했습니다. 경계값 근처에서 경고가 켜졌다 꺼지는 현상을 줄이기 위해 진입과 복귀 기준을 다르게 설정했습니다(히스테리시스).
- **실물 시험**　팬 받침판을 눌렀다 놓으며 고정 상태에 따라 경고가 달라지는 현상을 재현했습니다. 위험 단계에서 릴레이가 모터 전원을 차단하는 동작도 확인했습니다.

---

### <img src="./assets/vision.svg" width="26" height="26" align="top" alt="">  [TwinSight](https://github.com/sonjunho96-03/TwinSight) · AI 기반 실습 장비 대여·반납 시스템

Raspberry Pi 5 두 대가 `YOLOv8n`으로 장비 10종을 구분합니다. TOPST D3-G가 `MQTT`로 받은 사진을 AI-G에 보내면 `YOLOv8s`로 수량을 다시 확인합니다. 저는 **웹 화면과 회원별 반납 기한 관리**를 맡았습니다.

- **기획·디자인**　카메라 기반 장비 대여 방식을 제안하고 팀 로고와 대시보드를 디자인했습니다.
- **웹 개발**　`Python`과 `JavaScript`로 회원가입·로그인, 검수 목록, 대여 확정 및 반납 화면을 구현했습니다.
- **DB 공동 작업**　팀원이 설계한 `SQLite` 대여·반납 기록에 회원 정보와 반납 예정일을 연결했습니다. 관리자 화면에서 회원별 미반납 수량과 연체 일수를 조회할 수 있습니다.

[시연 영상 보기 · 1분 25초](https://github.com/sonjunho96-03/TwinSight/blob/main/docs/media/twinsight-demo.mp4)

---

### <img src="./assets/quiz.svg" width="26" height="26" align="top" alt="">  [Movie Poster Quiz](https://github.com/ruruo1385/mini_proj_one) · PySide6 기반 영화 퀴즈

포스터 일부를 보고 여섯 개의 보기에서 영화 제목을 맞히는 `Python` 게임입니다. **난이도별 화면 구성과 시간 제어**를 맡고, `PyInstaller`로 Windows 실행 파일을 만들었습니다.

- **화면 구성**　`PySide6`로 난이도 선택 화면을 만들고, 난이도에 따라 포스터를 4×5, 7×8, 10×12 조각으로 나눴습니다.
- **시간 제어**　포스터를 불러오는 동안 풀이 시간이 줄어들지 않도록 이미지가 준비된 뒤 `QTimer`를 시작했습니다. 문항마다 30초가 지나면 시간 초과로 처리합니다.
- **이미지 처리**　첫 조각에 정답이 노출될 가능성을 줄이기 위해 제목이 있을 만한 영역을 우선 피하도록 했습니다.
