# ‘잘 동작한다’는 마침표 앞에서 한 번 더 질문을 던지는 엔지니어, 정광근입니다.

### SoC Design Verification · RTL Design · FPGA

### 🔍 About Me

SystemVerilog와 UVM으로 RTL을 검증합니다. SPI에서는 전송 중단과 분주 경계 조건을 테스트했고, UART에서는 파형을 따라가며 테스트벤치가 데이터를 너무 일찍 읽는 문제를 찾아 수정했습니다.

FPGA에서는 MicroBlaze에 주변장치를 연결하고 C 드라이버로 보드 동작을 확인했습니다. V-TRAX에서는 INT8 CNN 입력 경로를 설계하고 C 참조 모델로 연산부에 전달되는 데이터를 검증했습니다.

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

- **[V-TRAX · INT8 CNN SoC](https://github.com/ky0nq/V-TRAX-Vision-AI-SoC)** — 6인 팀에서 CNN 입력 경로와 AXI4-Lite 제어를 담당하고, C 참조 모델로 데이터 순서와 핸드셰이크를 검증했습니다. 온디바이스 AI 시스템 반도체 설계 경진대회 최우수상 수상작입니다.
- **[SPI Master / Slave UVM 검증](https://github.com/fourevere/spi-uvm-verification)** — SPI Mode 0~3을 지원하는 RTL과 UVM 환경을 구현했습니다. Master 회귀는 정상 완료 235건, 예상 중단 19건, Scoreboard 실패 0건을 기록했고, 시나리오 × 모드 교차 커버리지를 81.25%에서 100%로 높였습니다.
- **[VGA 보안 홈캠](https://github.com/ky0nq/FPGA-OV7670-ISP-VGA)** — 6인 팀에서 마커 패턴 인증과 잠금 상태를 제어하는 FSM을 설계하고, 카메라·VGA 출력과 보드 간 UART 연동을 UVM으로 검증했습니다.
- **[MicroBlaze 기반 AXI4-Lite SoC](https://github.com/fourevere/axi4-lite-soc-design)** — AXI4-Lite 주변장치와 C 드라이버를 통합해 FPGA 보드에서 확인했습니다. GPIO 회귀는 215건 통과, 실패 0건을 기록했고, 정의한 6개 coverpoint를 모두 충족했습니다.
- **[UART·FIFO 자동 검증](https://github.com/fourevere/uart-fifo-sv-verification)** — 클래스 기반 테스트벤치에서 TX 샘플링 시점을 수정하고, 통합 루프백에서 송신값과 복원값을 비교해 100건 통과, 실패 0건을 확인했습니다.
- **[RV32I Single-Cycle CPU](https://github.com/fourevere/RV32I_instruction_types)** — 단일 사이클 CPU를 설계하고 C·Assembly 실행 파형을 대조해 `LH` 명령어의 부호 확장 오류를 찾아 수정했습니다.
- **[STM32 듀얼 보드 스마트 도어락](https://github.com/fourevere/stm32-dual-board-doorlock)** — STM32F411 두 보드에 인증·구동과 표시·관리 기능을 나누고, UART 프레임과 수신 FSM으로 연결했습니다.
- **[UART·FIFO 기반 센서·시계 통합 시스템](https://github.com/fourevere/uart_fifo_time_sensor)** — 2인 팀에서 DHT11 수신 FSM과 FND 표시 경로를 맡고, 센서 측정 완료 뒤 UART로 결과가 전송되도록 연결했습니다.
- **[UART·FIFO Loopback](https://github.com/fourevere/verilog/tree/main/20260429_uart_fifo)** — UART 9600 bps·8N1 송수신에 RX/TX FIFO를 연결하고, 시뮬레이션 파형과 PC 시리얼 터미널에서 동작을 확인했습니다.
- **[FPGA 스톱워치·디지털 시계](https://github.com/fourevere/Stopwatch_watch)** — 스톱워치 제어 FSM과 시간 계수 데이터패스를 설계하고, Lap 저장값과 실시간 계수의 전환을 보드에서 검증했습니다.
- **[AIB 맞춤형 스킨케어 시스템 · FACE BEAT](https://gwanggeun-portfolio.notion.site/AIB-4023a94ffca482d4a048014ee97f7571)** — 3인 팀을 이끌고 표정 분류 모델과 게임을 구현했습니다. Jetson Orin Nano에 TensorRT FP16 추론을 배포하고 Flask 서비스와 연결했습니다.
- **[Go KarT · 창고형 매장 자동결제 시제품](https://github.com/fourevere/go-kart)** — 7인 팀의 조장으로 Django 백엔드를 맡아 상품 인식 결과를 전자 영수증으로 구성하고 회원별 구매 내역에 연결했습니다.
- **[UVM Practices](https://github.com/fourevere/uvm-practices)** — Adder와 RAM을 대상으로 sequence, driver, monitor, scoreboard를 구성한 UVM 실습입니다.

### 🌐 Portfolio

프로젝트별 담당 범위와 설계·검증 과정은 [Notion 포트폴리오](https://gwanggeun-portfolio.notion.site/4e83a94ffca4820e93f8810650cfa010)에서 확인할 수 있습니다.
