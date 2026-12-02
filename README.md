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

- **[V-TRAX · INT8 CNN Accelerator SoC](https://github.com/ky0nq/V-TRAX-Vision-AI-SoC)** — Owned the AXI4-Lite control registers and CNN input datapath on a six-person team. Built a two-bank convolution-window cache and verified byte ordering, padding, and handshakes against a C reference model. Top Prize, On-Device AI System Semiconductor Design Competition.
- **[SPI Master/Slave RTL & UVM Verification](https://github.com/fourevere/spi-uvm-verification)** — Designed 8-bit full-duplex SPI RTL for modes 0–3 and built separate UVM environments for the master and slave. Master regression recorded 235 passing cases, 19 expected aborts, and zero scoreboard failures. Scenario-by-mode cross coverage rose from 81.25% to 100%.
- **[FPGA Security Camera with VGA Output](https://github.com/ky0nq/FPGA-OV7670-ISP-VGA)** — Designed the marker-pattern authentication and lockout FSM on a six-person team. Integrated UART control between two Basys 3 boards and contributed to UVM checks of the OV7670 camera and VGA paths. The authentication scoreboard passed all five tests.
- **[MicroBlaze AXI4-Lite SoC](https://github.com/fourevere/axi4-lite-soc-design)** — Integrated GPIO, timer, UART, I2C, and SPI peripherals and wrote C drivers for board-level testing. The GPIO UVM regression passed all 215 tests and hit every bin across six coverpoints.
- **[UART/FIFO SystemVerilog Verification](https://github.com/fourevere/uart-fifo-sv-verification)** — Built a class-based testbench for UART RX/TX, FIFO, and the ASCII decoder. Fixed an early TX sample in the monitor and verified 100 end-to-end loopback transactions with zero failures.
- **[RV32I Single-Cycle CPU](https://github.com/fourevere/RV32I_instruction_types)** — Implemented the control unit and datapath for arithmetic, load/store, branch, and jump instructions. Used C and assembly test programs to trace and fix a sign-extension bug in the LH instruction.
- **[Dual-Board STM32 Smart Door Lock](https://github.com/fourevere/stm32-dual-board-doorlock)** — Split keypad/RFID authentication and servo control from LCD and IR controls across two STM32F411 boards. Implemented the UART packet format, checksum, and receive FSM.
- **[FPGA Sensor and Clock System](https://github.com/fourevere/uart_fifo_time_sensor)** — Implemented the DHT11 receive FSM and seven-segment display path on a two-person team. Gated UART transmission on measurement completion so the system sends the new reading.
- **[UART/FIFO Loopback](https://github.com/fourevere/verilog/tree/main/20260429_uart_fifo)** — Implemented a 9,600-baud, 8N1 UART with RX/TX FIFO buffering. Checked frame timing in simulation and verified loopback with a PC serial terminal.
- **[FPGA Stopwatch and Digital Clock](https://github.com/fourevere/Stopwatch_watch)** — Designed the stopwatch control FSM, 10 ms counter, lap register, and seven-segment display logic. Verified on Basys 3 that the live counter continued while the stored lap time was displayed.
- **[AIB Skincare System · FACE BEAT](https://gwanggeun-portfolio.notion.site/AIB-4023a94ffca482d4a048014ee97f7571)** — Led a three-person team and built the facial-expression model and game. Deployed TensorRT FP16 inference on Jetson Orin Nano and integrated it with the Flask app. The classifier reached 98.98% accuracy on an internal test set of 883 images.
- **[Go KarT · Image-Based Checkout Prototype](https://github.com/fourevere/go-kart)** — Led a seven-person team and built the Django backend. Converted YOLOv5 product detections into itemized receipts and linked orders and purchase history to user accounts in MySQL.
- **[UVM Practices](https://github.com/fourevere/uvm-practices)** — Built SystemVerilog UVM examples for combinational and clocked adders and a 256 × 8 RAM. Implemented stimulus sequences, drivers, monitors, and scoreboards for arithmetic and memory checks.

### 🌐 Portfolio

프로젝트별 담당 범위와 설계·검증 과정은 [Notion 포트폴리오](https://gwanggeun-portfolio.notion.site/4e83a94ffca4820e93f8810650cfa010)에서 확인할 수 있습니다.
