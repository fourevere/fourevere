<h2 align="center">‘잘 동작한다’는 마침표 앞에서<br>한 번 더 질문을 던지는 엔지니어, 정광근입니다.</h2>

<p align="center">SoC Design Verification · RTL Design · FPGA</p>

### 🔍 About Me

디지털 시스템의 구조와 데이터 흐름을 이해하고, 설계한 하드웨어가 의도한 대로 동작하는지 확인하는 과정에 관심이 있습니다. 눈에 보이는 동작뿐 아니라 제어 흐름과 경계 조건까지 살펴보며, 시스템을 깊이 이해하는 엔지니어를 지향합니다.

RTL 설계·검증을 바탕으로 SoC 아키텍처와 하드웨어·소프트웨어 간 인터페이스에 대한 이해를 넓혀가고 있습니다. 설계 의도를 검증 시나리오로 구체화하고, 예상하지 못한 동작의 원인을 끝까지 추적하는 Design Verification 엔지니어로 성장하고자 합니다.

### 🛠️ Skills

**RTL 설계·검증**

- Verilog / SystemVerilog / UVM
- Testbench / Scoreboard / Functional Coverage
- RTL Simulation / Waveform Debugging

**FPGA·SoC**

- Basys 3 / Zybo Z7-20 / MicroBlaze
- AXI4-Lite / SPI / I2C / UART
- FSM / FIFO / Embedded C

**도구**

- Vivado / Vivado Simulator / Vitis
- Synopsys VCS / Verdi
- Git / GitHub / Logic Analyzer

### 📌 Featured Projects

<details>
<summary><strong><a href="https://github.com/ky0nq/V-TRAX-Vision-AI-SoC">V-TRAX · INT8 CNN SoC</a></strong> — CNN 입력 데이터패스 설계·검증</summary>

AXI4-Lite 제어 레지스터와 CNN 입력 데이터패스, 2뱅크 윈도 캐시 설계. C reference model로 바이트 순서·패딩·핸드셰이크 검증. 온디바이스 AI 시스템 반도체 설계 경진대회 최우수상.

</details>

<details>
<summary><strong><a href="https://github.com/fourevere/spi-uvm-verification">SPI RTL &amp; UVM Verification</a></strong> — SPI Mode 0~3 설계·UVM 검증</summary>

8비트 전이중 SPI Mode 0~3 RTL과 Master·Slave UVM 테스트벤치 구현. 분주 경계·리셋·전송 중단을 검증해 Master 회귀 235건 통과, 예상 중단 19건, Scoreboard 실패 0건을 기록했고, 시나리오 × 모드 교차 커버리지를 81.25%에서 100%로 높임.

</details>

<details>
<summary><strong><a href="https://github.com/ky0nq/FPGA-OV7670-ISP-VGA">FPGA Security Camera</a></strong> — 마커 인증 FSM·UART 연동</summary>

OV7670 카메라 영상의 원본·블러 전환과 마커 패턴 인증을 구현한 프로젝트. 인증·잠금 FSM과 보드 간 UART 제어 연동을 담당하고, 카메라·VGA 경로의 UVM 검증에 참여. 인증 Scoreboard 5건 통과.

</details>

<details>
<summary><strong><a href="https://github.com/fourevere/axi4-lite-soc-design">MicroBlaze AXI4-Lite SoC</a></strong> — 주변장치 통합·GPIO UVM 검증</summary>

GPIO·Timer·UART·I2C·SPI를 MicroBlaze에 AXI4-Lite로 연결하고, C 드라이버로 RFID 출결·초음파 거리 측정 등 5개 모드를 한 보드에서 구현. GPIO UVM 회귀 215건 통과. 정의한 6개 coverpoint의 모든 bin 충족.

</details>

<details>
<summary><strong><a href="https://github.com/fourevere/uart-fifo-sv-verification">UART/FIFO SV Verification</a></strong> — 클래스 기반 테스트벤치·통합 검증</summary>

UART RX/TX·FIFO·ASCII Decoder용 클래스 기반 테스트벤치 구현. TX Monitor의 샘플링 타이밍을 수정하고 통합 루프백 100건 통과.

</details>

<details>
<summary><strong><a href="https://github.com/fourevere/RV32I_instruction_types">RV32I Single-Cycle CPU</a></strong> — 제어 유닛·데이터패스 구현</summary>

산술·Load/Store·분기·Jump 명령의 제어 유닛과 데이터패스 구현. C·Assembly 실행 파형을 추적해 `LH` 명령의 부호 확장 오류 수정.

</details>

<details>
<summary><strong><a href="https://github.com/fourevere/stm32-dual-board-doorlock">STM32 Smart Door Lock</a></strong> — 듀얼 보드 인증·UART 제어</summary>

STM32F411 두 대에 키패드·RFID 인증 및 서보 제어와 LCD·IR 제어를 분담. 보드 간 UART 패킷, 체크섬, 수신 FSM 구현.

</details>

<details>
<summary><strong><a href="https://github.com/fourevere/uart_fifo_time_sensor">FPGA Sensor &amp; Clock System</a></strong> — DHT11 수신·표시·UART 연동</summary>

UART 명령으로 시계·스톱워치·HC-SR04 거리·DHT11 온습도 모드를 전환하는 Basys 3 시스템. DHT11 수신 FSM과 7세그먼트 표시를 맡고, 측정이 끝난 뒤 새 값이 UART로 전송되도록 제어.

</details>

<details>
<summary><strong><a href="https://github.com/fourevere/verilog/tree/main/20260429_uart_fifo">UART/FIFO Loopback</a></strong> — UART·FIFO 연결 및 보드 검증</summary>

9,600 bps·8N1 UART 송수신기에 RX/TX FIFO 연결. 시뮬레이션으로 프레임 타이밍을 확인하고 PC 시리얼 터미널로 루프백 검증.

</details>

<details>
<summary><strong><a href="https://github.com/fourevere/Stopwatch_watch">Stopwatch &amp; Digital Clock</a></strong> — 스톱워치 FSM·Lap·FND 설계</summary>

스톱워치 FSM, 10 ms 카운터, Lap 레지스터, 7세그먼트 표시 로직 설계. Lap 저장값 표시 중에도 실시간 카운터가 동작하는지 Basys 3에서 확인.

</details>

<details>
<summary><strong><a href="https://github.com/fourevere/facebeat-ai-skincare-lab">AIB Skincare System</a></strong> — 표정 모델·TensorRT FP16 배포</summary>

표정 분류 모델·게임 구현. Jetson Orin Nano에 TensorRT FP16 추론을 배포하고 Flask와 연동. 내부 테스트 이미지 883장 기준 분류 정확도 98.98%.

</details>

<details>
<summary><strong><a href="https://github.com/fourevere/go-kart">Go KarT</a></strong> — Django 기반 주문·구매 내역 구현</summary>

Django 백엔드 담당. YOLOv5 상품 인식 결과를 품목별 전자 영수증으로 만들고, MySQL에서 회원별 주문·구매 내역과 연결.

</details>

<details>
<summary><strong><a href="https://github.com/fourevere/uvm-practices">UVM Practices</a></strong> — 가산기·RAM UVM 검증</summary>

조합·클록 기반 가산기와 256 × 8 RAM용 SystemVerilog UVM 예제 작성. Sequence·Driver·Monitor·Scoreboard로 가산 결과와 메모리 읽기·쓰기 검증.

</details>

### 🌐 Portfolio

프로젝트별 담당 범위와 설계·검증 과정은 [Notion 포트폴리오](https://gwanggeun-portfolio.notion.site/4e83a94ffca4820e93f8810650cfa010)에서 확인할 수 있습니다.
