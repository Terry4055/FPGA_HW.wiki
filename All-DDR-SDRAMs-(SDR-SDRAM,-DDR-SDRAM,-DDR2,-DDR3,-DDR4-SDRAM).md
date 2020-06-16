- SDRAM 특징
  - 시스템 클럭과 동기된 입출력 회로 (동기화 I/O)
  - Burst Access
  - MultiBank
  - Command 형식의 Access(Mode Register의 Programming)
  - Pipe-lined Data Path

- 비동기 DRAM과의 비교
  - 비동기 DRAM에서 Latency는 DRAM 자체에서 소모되는 Delay 외에도, DRAM Controller가 DRAM의 특성을 System Clock에 동기화 시키는데 소요되는 지연도 포함된다. 즉 DRAM의 자체적인 동작 외에 제어를 위한 동작까지도 Latency에 포함되어 있던 것
  - SDRAM(동기화 DRAM)은 DRAM내에서의 동작도 최대한 버스 클럭에 동기화하여 이루어지도록 해서 DRAM Controller에 의한 버스클럭 동기화시에 소요되는 시간과 interleaving control등에 추가되는 시간들을 제거하여, DRAM의 속도를 버스 클럭의 정수 배로 고정 시켜 속도 및 시스템 설계 편리성이 올라갔다.

- SDR SDRAM
  - CS#, RAS#, CAS# 등의 제어 신호들의 Clock Cycle의 상승엣지에서 한꺼번에 Control Logic으로 입력 받아 현재 명령을 Decoding 하여 이에 해당하는 제어 신호들을 생성하게 된다. Data 입, 출력 역시 OE#, WE# 신호에 의해 직접 제어 받지 않고, Control Logic에서 생성된 신호의 제어를 통해 이루어 진다. 
  - SDRAM 동작 클럭은 66MHz, 100MHz, 133MHz, 166MHz
  - Address 입력은 RAS#가 Enable 되었을 때, 입력된 값은 Row Address로 인식하고, CAS#가 Enable 되었을 떄의 값은 Column Address로 인식하지만, 각 신호들이 한 Clock Cycle 동안만 유효한 값을 가지면 된다는 점이 비동기 DRAM과 비교했을 때 다르다. 
  - CAS Latency(CL)는 Read 명령이 접수된 시점부터 첫번째 Data가 출력 될 때까지의 Delay를 Clock 수로 나타낸 수치이다. 즉 Read 명령이 n번째 Clock Edge에서 입력되고 CL이 m이라고 하면, 첫번째 Data는 n+m번째 Clock Edge에서 출력 된다.

- DDR SDRAM
  - Data Rate를 SDR에 비해 2배로 늘린 것(Clock은 상승, 하강 엣지시 2번 데이터 접근)
  - 이론적으로 간단하지만 동작 속도가 빨라짐에 따라 Data Window가 작아져 Noise 마진이 급격히줄어 들었다.
  - Clock 속도가 올라감에 따라 Timing Margin이 점점 줄어 든다.
  - 이 때문에, Clock 신호의 전달 경로를 Data가 전달되는 경로와 같이 한다면 이들 Timing Margin을 없앰으로써 유효한 Data window 시간을 늘릴 수 있을 것이다. 그래서 DDR SDRAM은 Data 전송을 위한 전용 Clock 인 Data Strobe핀을 추가하여 Data Timing Window를 확보하게 된다.
  - 즉 DDR SDRAM에서는 데이터를 전송 할 때에 Data Strobe신호(DQS)도 같이 전송하고, Data Read시 Controller 측에서는 Data Strobe의 상승/하강 엣지 기준으로 Data를 입력 받게 되는 것이다. Write시에는 Controller가 Memory로 Data를 보낼 때에는 Data Strobe의 방향도 Controller에서 메모리로 바뀌게 된다.
  - 이외에도 동작 주파수가 증가함에 따라 전력 소모량 및 발열량도 증가하게 되는데 동작 전압을 LVCMOS33에서 SSTL25로 변경