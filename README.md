<h1 align="center">‘잘 동작한다’는 마침표 앞에서<br>한 번 더 질문을 던지는 엔지니어, 정광근입니다.</h1>

<p align="center">SoC Design Verification · RTL Design · FPGA</p>

<p align="center">
  <a href="https://gwanggeun-portfolio.notion.site/4e83a94ffca4820e93f8810650cfa010">소개 및 프로젝트 기록 (Notion)</a>
</p>

---

### About Me

Verilog와 SystemVerilog로 디지털 회로를 설계하고, UVM 테스트벤치와 FPGA 보드에서 동작을 확인합니다. 특히 리셋이나 전송 중단처럼 제어 신호가 바뀌는 시점에 데이터가 어떻게 처리되는지 파형으로 추적합니다.

V-TRAX에서는 CNN 가속기의 AXI4-Lite 제어 레지스터와 영상 입력 경로를 설계했습니다. MicroBlaze 프로젝트에서는 주변장치 5종을 통합하고 C 드라이버를 작성해 하드웨어와 소프트웨어의 연동을 확인했습니다.

### Skills

**RTL Design & Verification**

- Verilog / SystemVerilog
- UVM
- Testbench / Scoreboard / Functional Coverage
- Waveform Debugging

**FPGA & SoC**

- Basys 3 / Zybo Z7-20
- MicroBlaze / AXI4-Lite
- FSM / FIFO

**Embedded Systems**

- Embedded C / C++
- Linux
- STM32F411 / Arduino Mega 2560
- Raspberry Pi / Jetson Orin Nano
- TOPST AI-G / APACHE6
- SPI / I2C / UART

**AI & Software**

- Python
- PyTorch / TensorRT
- OpenCV
- Flask / Django
- MySQL

**Tools & Platforms**

- Vivado / Vivado Simulator
- Vitis
- Synopsys VCS / Verdi
- Git / GitHub
- Logic Analyzer

### Projects

#### RTL Design & Verification

<details>
<summary><strong><a href="https://github.com/fourevere/spi-uvm-verification">SPI RTL &amp; UVM Verification</a></strong> — SPI Mode 0~3 설계·UVM 검증</summary>

8비트 전이중 SPI Mode 0~3 RTL과 Master·Slave UVM 테스트벤치 구현. 분주 경계·리셋·전송 중단을 검증해 Master 회귀 235건 통과, 예상 중단 19건, Scoreboard 실패 0건을 기록했고, 시나리오 × 모드 교차 커버리지를 81.25%에서 100%로 높임.

</details>

<details>
<summary><strong><a href="https://github.com/fourevere/uart-fifo-sv-verification">UART/FIFO SV Verification</a></strong> — 클래스 기반 테스트벤치·통합 검증</summary>

UART RX/TX·FIFO·ASCII Decoder용 SystemVerilog 테스트벤치 구현. TX Monitor의 샘플링 타이밍을 수정하고 통합 루프백 100건 통과.

</details>

<details>
<summary><strong><a href="https://github.com/fourevere/RV32I_instruction_types">RV32I Single-Cycle CPU</a></strong> — 제어 유닛·데이터패스 구현</summary>

SystemVerilog 기반 RISC-V 단일 사이클 CPU 설계. 명령어 해석부터 연산·메모리 접근·결과 저장까지 실행 경로 구현. 시뮬레이션 파형으로 연산 결과와 분기·점프 동작 검증.

</details>

<details>
<summary><strong><a href="https://github.com/fourevere/uvm-practices">UVM Practices</a></strong> — 가산기·RAM UVM 검증</summary>

조합·클록 기반 가산기와 256 × 8 RAM용 SystemVerilog UVM 예제 작성. Sequence·Driver·Monitor·Scoreboard로 가산 결과와 메모리 읽기·쓰기 검증.

</details>

#### FPGA & SoC Design

<details>
<summary><strong><a href="https://github.com/ky0nq/V-TRAX-Vision-AI-SoC">V-TRAX · INT8 CNN SoC</a></strong> — CNN 입력 데이터패스 설계·검증</summary>

AXI4-Lite 제어 레지스터와 CNN 입력 데이터패스, 2-Bank Window Cache 설계. C reference model로 바이트 순서·패딩·핸드셰이크 검증.

</details>

<details>
<summary><strong><a href="https://github.com/ky0nq/FPGA-OV7670-ISP-VGA">FPGA Security Camera</a></strong> — 마커 인증 FSM·UART 연동</summary>

OV7670 카메라 영상의 원본·블러 전환과 마커 패턴 인증을 구현한 프로젝트. 인증·잠금 FSM과 보드 간 UART 제어 연동을 담당하고, 카메라·VGA 경로의 UVM 검증에 참여.

</details>

<details>
<summary><strong><a href="https://github.com/fourevere/axi4-lite-soc-design">MicroBlaze AXI4-Lite SoC</a></strong> — 주변장치 통합·GPIO UVM 검증</summary>

GPIO·Timer·UART·I2C·SPI를 MicroBlaze에 AXI4-Lite로 연결하고, RFID·초음파 등 센서를 이용하여 5개 IP를 한 보드에서 구현. GPIO UVM 회귀 215건 통과. 정의한 6개 coverpoint의 모든 bin 충족.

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

#### Embedded Systems

<details>
<summary><strong><a href="https://github.com/Fabless-Academy/FI-05-14_JGG#개발-배경">Telechips · Zonal Architecture</a></strong> — 끼어들기 감지·IVI 경고 연동</summary>

차선 경계와 차량의 상대 위치로 끼어들기를 판정하고, 차량 검출이 일시적으로 끊길 때 우측 진입 경고가 누락되는 문제를 수정. 합성 좌표 시험에서 좌우 진입 20건 모두 경고 방향 일치, 차선 경계만 이동한 20건은 오경보 0건.

</details>

<details>
<summary><strong><a href="https://github.com/Fabless-Academy/FI-05-14_JGG#시스템-구성과-역할-분담">NEXTCHIP · APACHE6</a></strong> — 전방 보행자의 주행 경로 진입 예측·위험 경고</summary>

차량에 가려진 보행자의 위치를 최대 2초간 추정하고, 다시 보이면 관측 위치로 위험도를 재평가. APACHE6 전방 단독 시험에서 동일한 77프레임 영상을 TRICHIMERA와 YOLOv8s로 각각 8회씩 실행해 매회 경고 발생 확인.

</details>

<details>
<summary><strong><a href="https://github.com/fourevere/stm32-dual-board-doorlock">STM32 Smart Door Lock</a></strong> — 듀얼 보드 인증·UART 제어</summary>

STM32F411 보드 2대로 키패드·RFID 인증 및 서보 제어와 LCD·IR 제어를 구현. 보드 간 UART packet, checksum, 수신 FSM 구현.

</details>

#### AI & Software

<details>
<summary><strong><a href="https://github.com/fourevere/facebeat-ai-skincare-lab">AIB Skincare System</a></strong> — 표정 모델·TensorRT FP16 배포</summary>

표정 분류 모델·게임 구현. Jetson Orin Nano에 TensorRT FP16 추론을 배포하고 Flask와 연동. 내부 테스트 이미지 883장 기준 분류 정확도 98.98%.

</details>

<details>
<summary><strong><a href="https://github.com/fourevere/go-kart">Go KarT</a></strong> — Django 기반 주문·구매 내역 구현</summary>

Django 백엔드 담당. YOLOv5 상품 인식 결과를 품목별 전자 영수증으로 만들고, MySQL에서 회원별 주문·구매 내역과 연결.

</details>
