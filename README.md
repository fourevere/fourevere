# RTL의 동작을 파형으로 확인하고, 테스트로 남기는 정광근입니다.

### SoC Design Verification · RTL Design · FPGA

### 🔍 About Me

SystemVerilog와 UVM으로 RTL을 검증합니다. SPI에서는 전송 중단과 분주 경계 조건을 테스트했고, UART에서는 파형을 따라가며 테스트벤치가 데이터를 너무 일찍 읽는 문제를 찾아 수정했습니다.

FPGA에서는 MicroBlaze에 주변장치를 연결하고 C 드라이버로 보드 동작을 확인했습니다. V-TRAX 팀 프로젝트에서는 INT8 CNN 입력 경로를 설계하고 C 참조 모델 기반 UVM 환경에서 연산부와의 데이터 전달을 검증했습니다.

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

- Vivado / Vivado Simulator
- Synopsys VCS / Verdi
- Git / GitHub

### 📌 Featured Projects

- **V-TRAX · INT8 CNN SoC** — 6인 팀에서 CNN 입력 경로와 AXI4-Lite 제어를 담당하고, C 참조 모델로 데이터 순서와 핸드셰이크를 검증했습니다. 팀은 최종 프로젝트 경진대회에서 최우수상을 받았습니다.
- **SPI Master / Slave UVM 검증** — SPI Mode 0~3을 지원하는 RTL과 UVM 환경을 구현했습니다. Master 회귀는 정상 완료 235건, 예상 중단 19건, Scoreboard 실패 0건을 기록했고, 시나리오 × 모드 교차 커버리지를 81.25%에서 100%로 높였습니다.
- **MicroBlaze SoC** — AXI4-Lite 주변장치와 C 드라이버를 통합해 FPGA 보드에서 확인했습니다. GPIO 회귀는 215건 통과, 실패 0건을 기록했고, 정의한 6개 coverpoint를 모두 충족했습니다.
- **UART·FIFO 자동 검증** — 클래스 기반 테스트벤치에서 TX 샘플링 시점을 수정하고, 통합 루프백에서 송신값과 복원값을 비교해 100건 통과, 실패 0건을 확인했습니다.
- **[UVM Practices](https://github.com/fourevere/uvm-practices)** — Adder와 RAM을 대상으로 sequence, driver, monitor, scoreboard를 구성한 UVM 실습입니다.
- **[RV32I Instruction Types](https://github.com/fourevere/RV32I_instruction_types)** — RV32I 명령어 형식별 제어와 데이터패스를 구현한 단일 사이클 CPU 실습입니다.
- **[UART FIFO Time Sensor](https://github.com/fourevere/uart_fifo_time_sensor)** — UART·FIFO, 시계·스톱워치, 거리·온습도 센서를 연동한 Basys 3 프로젝트입니다.
